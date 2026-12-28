# Changelog

Format based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), versioned with
[SemVer](https://semver.org/). Ongoing changes accumulate under "Unreleased" until the next
version.

## [Unreleased]

## [0.12.0] - 2026-12-28

### Added

- **Voxtral Mini Transcribe 3.1 (`voxtral-mini-transcribe-3-1`) added and set as the default Mistral model.** Public preview (2026-12-21): diarization across 54 languages. Measured 2026-12-28: a 1 h 29 recording passes in one request (99.9% covered, split server-side, 6 speakers) and the chunked path with diarization completes 32/32 chunks — same send limits as Voxtral 3 (1 h 30 single-request cap).

### Changed

- **Voxtral 3 single-request cap raised from 45 minutes to 1 h 30**, like Transcribe 2. Mistral now
  splits long audio server-side: a 1 h 29 recording is transcribed in full in one request on both
  `voxtral-mini-transcribe-3` and `voxtral-small-transcribe-3`, with speaker identities kept across
  the whole meeting. Recordings between 45 min and 1 h 30 no longer fall back to chunks.

## [0.11.0] - 2026-11-19

### Added

- **Per-request timeout (10 minutes) on transcription API calls.** A request whose connection the server accepts but never answers used to hang forever, so no retry ever fired and the "finishing" phase could stay stuck indefinitely. A timeout is now aborted and retried like any network error (F-TR-08).
- **Restart transcription while "finishing" is in progress.** The popup button is now also shown during `processing` (labelled "Restart transcription"): clicking it kills the in-flight pipeline — including any hung request — and relaunches it on the same audio chunks, still in OPFS. Nothing is lost.
- **Session state persisted in `chrome.storage.local`** (was `storage.session`). After a browser restart in the middle of "finishing", the recording is no longer orphaned: the audio chunks survive in OPFS and the popup still offers to reprocess the transcription, until a new recording starts.

### Changed

- When "download the audio as well" is enabled, the `.webm` download now starts **as soon as recording stops**, in parallel with the transcription, instead of waiting for the transcript. The `.md` still arrives at the end.

### Fixed

- Clicking "Restart transcription" during the brief Stop→processing window can no longer kill the offscreen document in the middle of flushing the last audio chunks (which would have truncated the recording): the pipeline is only interrupted when one is actually in flight, and post-capture messages are serialized in the offscreen document.
- An interrupted download is no longer recorded as a success (it no longer blocks later retries), blob URLs are revoked once consumed, and a retry after a successful run no longer re-downloads the `.webm` (downloads are merged, not overwritten).
- The retry button is disabled while a Start is in flight, so `RETRY_PIPELINE` can't race a `START_RECORDING` whose offscreen would prune the chunks being reprocessed.
- The mic-permission integration test seeded the session state in `chrome.storage.session`; it now seeds `chrome.storage.local`, where the service worker actually reads it (the test was passing vacuously).
- Orphaned sessions (`recording`/`processing` without an offscreen document) are now also normalized on `chrome.runtime.onStartup`, not just when the service worker wakes up: after a browser restart, the popup no longer shows a phantom "recording", and the saved chunks can be reprocessed.
- A pipeline restart now also asks the offscreen document whether a pipeline is actually running (`PIPELINE_STATUS`), so a hung "finishing" can be killed even if the service worker was restarted in between (the in-memory flag alone was reset).
- If the pipeline fails while the `.webm` download is in flight, the download is awaited before the offscreen document is closed (closing it would revoke the blob and truncate the audio), and the downloaded filename is recorded in the session state immediately — a later retry neither loses the audio nor downloads it twice.

## [0.10.0] - 2026-10-29

### Added

- **Microphone selector** in the popup. It defaults to the system microphone (shown by name), and
  the choice is remembered. Until now the extension always recorded Chrome's default microphone,
  which may not be the one picked in the meeting app. A **level meter** under the selector shows the
  selected microphone's input before recording, to find the right device when its name is unclear.
- While recording, the popup shows **which microphone is actually being recorded**, next to the
  level meters.
- If the saved microphone is no longer connected, recording starts on the system default and the
  popup says so instead of failing.
- If the microphone is disconnected while recording, recording switches to the system default
  microphone without stopping, and the popup says so. If no microphone can be reopened, the popup
  warns that only the meeting audio is still being recorded.

- The popup warns that the extension doesn't have microphone access **before** you click Start,
  with a button to allow it. If access was blocked in Chrome, it links to the extension's Chrome
  settings instead, the only place where it can be unblocked.

### Changed

- Clearer microphone errors. The raw browser message ("Permission dismissed") is replaced with an
  explanation and what to do. A missing microphone, a microphone used by another application, or
  one blocked by the operating system (macOS privacy settings) is no longer reported as a
  permission problem, and no longer offers a permission page that couldn't fix it.
- The microphone permission page tells whether access is already allowed, and handles the case
  where it was blocked.

### Fixed

- After allowing the microphone, the popup no longer keeps showing the permission error until the
  browser is restarted.
- The level meters were shown in the popup even when not recording.

## [0.9.0] - 2026-10-27

### Added

- Mistral **Voxtral 3** model presets: `voxtral-mini-transcribe-3` (Voxtral Mini Transcribe 3) and
  `voxtral-small-transcribe-3` (Voxtral Small Transcribe 3, higher accuracy).

### Changed

- **Voxtral Mini Transcribe 3 is the new default model.** A model already chosen in the settings is
  kept. Transcribe 2 stays available as "Voxtral Mini Transcribe 2" (`voxtral-mini-latest`, which
  still points to `voxtral-mini-2602` on Mistral's side): it handles up to 1 h 30 in a single
  request, versus 45 minutes for Voxtral 3.
- Single-request transcription is capped at **45 minutes** with Voxtral 3 models, versus 1 h 30
  with Transcribe 2. Voxtral 3 counts the transcript in its 65,536-token context window along with
  the audio, so a long recording is either refused (1 h 29) or, worse, accepted and cut off without
  any error (1 h 25 came back with only its first 5 minutes). Longer meetings are chunked, so
  speaker labels are only consistent within each chunk.

### Fixed

- A Mistral response that fills the whole context window is now treated as truncated, and the
  recording is transcribed again in chunks, instead of exporting an incomplete transcript as if it
  were complete.
- Segments are sorted by start time even when the whole meeting is sent in a single request.
  Voxtral 3 may return overlapping diarized segments, and the export relied on the provider's order.
  A segment that overlaps the previous one no longer shortens the speaking turn or paragraph it
  belongs to.

## [0.8.0] - 2026-09-10

### Changed

- Markdown export, provider without diarization (OpenAI, or Mistral with the option off) but with
  timestamped segments: the transcript is now timestamped paragraphs (`(HH:MM:SS)` prefix, `---` at
  each chunk boundary) instead of a single wall of text. The plain undelimited block is kept only as
  a last resort, for a model that returns no timestamps at all.

## [0.7.0] - 2026-09-08

### Added

- **Single-request transcription** when the recording fits within the provider's limits. The point
  is not speed but diarization: a single pass assigns speakers across the whole meeting, whereas
  chunking re-attributed them for every chunk. The export therefore names speakers again
  (`**Speaker 0**`) and reports `speakers: N`. Measured against the Mistral API: 1 h 29 min goes
  through in a single request, transcribed at 99.9% of its duration.
- Automatic fallback to chunking: either upfront, when duration or size exceed the provider's
  limits — the decision is then made before any upload, so an overage never costs several minutes
  of wasted upload — or after a failure that chunking can resolve. An invalid key or an exhausted
  quota does not trigger this fallback: replaying it once per chunk would only burn requests.

- `npm run test:one-shot`: manual probe that sends an entire recording in a single request, reports
  acceptance or rejection along with the provider's error body, and checks that the transcription
  actually covers the full duration — an API may accept an overly long file and transcribe only its
  beginning without raising an error. `npm run test:real-api` now only runs the chunked path.
- `src/providers/limits.ts`: upload limits per provider and per model, measured against the real
  APIs rather than taken from their documentation (Mistral's contradicts itself: 60 min on one
  page, 3 h on another). This is what will decide, before any network call, between a single
  request and chunking.

### Changed

- The continuous audio track is now **always** recorded, not only when the "download audio" option
  is checked: it is what makes single-request transcription possible, and it cannot be
  reconstructed afterwards from the chunks. The user option now only governs the audio file output.
- Speaker identifiers from providers are normalized for display: Voxtral returns `speaker_1`, the
  export used to output `**speaker_1**` in lowercase instead of `**Speaker 1**`.

- Markdown export, transcription produced from multiple chunks: the "Speaker N" labels are no
  longer displayed. They were misleading — the provider attributes identities independently for
  each chunk, so "Speaker 0" before and after a boundary is not the same person, and a warning at
  the top of the file is not enough to keep in mind in the middle of the document. Diarization is
  now only used for formatting: one paragraph per speaking turn, prefixed with its timestamp
  `(HH:MM:SS)`. The former `**Chunk N**` subheadings are replaced by a `---` rule, which marks the
  seam without exposing an internal notion.
- The frontmatter no longer reports `speakers: N` in that case: the count was adding up identifiers
  local to each chunk.
- When the whole transcription fits in a **single request**, nothing changes: identities are
  consistent from start to end, the `**Speaker N**` labels and the `speakers:` count are kept.

## [0.6.0] - 2026-09-03

### Added

- "Reprocess transcription" button in the popup: as long as no new recording has started, a session
  that already completed successfully can be reprocessed (the chunks are still in OPFS), not only a
  failed session. A small "Previous recording available" text indicates this when the popup is
  reopened on a completed session.

## [0.5.0] - 2026-09-03

### Fixed

- A chunk with no speech (silence) caused the timestamps of the whole meeting to be lost, with the
  warning "The model in use does not return timestamps", even though the other chunks did have
  them. Confirmed against the Voxtral API: a silent chunk legitimately returns `segments: []`. That
  chunk now contributes nothing to the merge instead of degrading the whole document into raw
  concatenation.

### Changed

- Default chunking: 3 min / 10 s overlap (instead of 5 min / 30 s) — shorter chunks, more
  responsive to transcribe as the recording goes.
- `npm run test:real-api`: audio duration detection robust to MediaRecorder webm files without
  Cues/Duration in the header (full decoding instead of reading container metadata). Also checks
  that the timestamps returned by the provider fall within the bounds of the transcribed chunk,
  instead of silently assuming their unit and reference frame. Actually validated against Mistral
  (diarization) and OpenAI.

## [0.4.0] - 2026-09-01

### Added

- Recording reminder: when opening a page recognized as a video call, a system notification
  reminds to start the capture. Nothing is recorded automatically — starting remains a click on
  the extension icon, the only gesture that grants the permission to capture the tab.
- "Meeting reminder" settings: the list of meeting URLs (Meet, Teams, Zoom, Jitsi, Whereby,
  Webex…) is pre-filled and fully editable — one pattern per line, `*` as wildcard. Removing a line
  is enough to stop being reminded on that site; the whole option is disabled with a checkbox.

### Changed

- New `tabs` and `notifications` permissions, required by the reminder above: `tabs` because
  Chrome removes tab URLs without it, `notifications` to display the reminder. URLs are compared
  against the patterns then discarded — never stored nor sent. See
  `docs/permissions-audit.md`.

## [0.3.0] - 2026-08-30

### Added

- "Retry transcription" button in the popup: after a failure (network, key, API overload), the
  chunks remain in OPFS and the full pipeline can be re-run on the same session, without
  re-recording.
- `npm run test:real-api`: manual validation of the pipeline against a real API (Mistral/OpenAI),
  outside CI and outside `npm test` — splits a real audio file into chunks via `ffmpeg`, API key
  and audio file provided through environment variables, never committed.

### Changed

- Diarized transcription: consecutive segments from the same speaker are now grouped into a single
  paragraph (one speaking turn), instead of one paragraph per raw segment returned by the API
  (~10s). Grouping stops at each chunk boundary, because speaker identifiers are not matched from
  one chunk to the next.

### Fixed

- `downloadAndWait` would block forever when the downloaded file was tiny (e.g. a fully failed
  transcription): the download sometimes completed before the `chrome.downloads.onChanged` listener
  was attached. The current download state is now checked in addition to future events.

## [0.2.0] - 2026-08-29

First numbered release. Everything before it had accumulated under "Unreleased" since scaffolding:
the full recording → transcription → export chain stands in Chromium, but had never yet seen a
real API or a real video call.

### Added

- PRD and architecture (v0.3), permissions audit.
- Scaffolding: TypeScript strict, Vite, MV3 manifest.
- Capture chain: popup → service worker → offscreen document, mic + tab mix with audio
  re-injection, chunks written to OPFS during recording.
- Transcription: Mistral / OpenAI / custom endpoint providers, chunks → merge → Markdown export
  pipeline, download at the end of the session.
- Popup UI (start/stop, duration, levels) and settings page (provider, keys, options), in English.
- "REC" badge on the toolbar icon while recording, visible even with the popup closed.
- Toolbar icon turning red while recording, grey at rest: the state can be read without opening
  the popup, and the icon no longer pretends to record permanently.
- Warning and "Chunk N" sections in the exported markdown, to flag the speaker-identity break
  across chunks (unresolved in the MVP).
- End-to-end integration test in Chromium (`npm run test:e2e`).
- Logo: open ring in three arcs around a central dot (`src/assets/logo.svg`), declined into
  16/32/48/128 icons declared in the manifest.

### Changed

- VU meters (mic/tab): switched from a linear RMS scale to a dB scale — a normal voice stayed
  nearly invisible on the bar, the ear perceives loudness logarithmically.
- Exported transcription: the blockquote (`> …`) is removed, the transcription is plain markdown —
  it added nothing beyond superfluous formatting.

### Fixed

- `npm run build` on a freshly cloned repo: explicit error message when `node_modules/` is
  missing, instead of a stack trace pointing at the wrong file.
- API key placeholder in the settings: it displayed `sk-…` for all providers even though only
  OpenAI uses that format (Mistral, for instance, does not).
