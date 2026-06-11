# Research: sources/bpf-next/tools/perf/util/sideband_evlist.c

Source group: `group-004560-a6750f57bfd8`
Grouped report: `Docs/researches/groups/group-004560-a6750f57bfd8_research.md`

## `sources/bpf-next/tools/perf/util/sideband_evlist.c`
- Purpose: manages a side-band `evlist` whose events are read asynchronously on a polling thread and dispatched to per-evsel callbacks.
- Important symbols/config: `evlist__add_sb_event()`, `evlist__set_cb()`, `evlist__start_sb_thread()`, `evlist__stop_sb_thread()`, and the worker `perf_evlist__poll_thread()`.
- Dependencies: perf event-list/mmap APIs, `pthread`, `sched.h` (`unshare(CLONE_FS)`), `perf_can_sample_identifier()`, and event-to-evsel resolution helpers.
- Integration role: creates/open/enables side-band events, mmaps their buffers, then drains them in a background thread so clients can react to metadata-like events without mixing them into the main session flow.
- Risks: start-up failure paths call `evlist__delete(evlist)` internally, which can leave the caller with a stale pointer if it still assumes ownership; callbacks run on the poll thread and must be thread-safe; `unshare(CLONE_FS)` is attempted without error handling; the code forces `sample_id_all` and watermark settings on events.
- Study notes: side-band dispatch is per-evsel via `evsel->side_band.cb`; when multiple entries exist, sample identifier support is configured so the thread can map incoming records back to the right evsel.
