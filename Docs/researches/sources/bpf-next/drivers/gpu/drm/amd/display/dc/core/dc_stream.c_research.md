# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/core/dc_stream.c

Source group: `group-001386-634ae94bfc2a`
Grouped report: `Docs/researches/groups/group-001386-634ae94bfc2a_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/core/dc_stream.c`

- Purpose: stream object construction/copy/lifetime plus runtime operations tied to an existing stream, especially cursor programming, writeback, metadata, logging, and luminance/flicker calculations.
- Important symbols/configuration: construction/lifetime (`dc_stream_construct`, `dc_create_stream_for_sink`, `dc_copy_stream`, retain/release), signal derivation (`update_stream_signal`), cursor APIs (`dc_stream_set/program_cursor_attributes`, `dc_stream_set/program_cursor_position`), writeback APIs, dynamic metadata API, RMCM 3DLUT allocation helpers, and flicker/luminance helpers such as `dc_stream_calculate_max_flickerless_refresh_rate`.
- Dependencies: consumes sink-provided EDID/audio fields, current-state pipe topology, hardware sequencing callbacks in `dc->hwss`, DMUB cursor-offload helpers, writeback blocks (`dwbc`), and state helpers from `dc_state.c`.
- Integration role: bridges user-visible stream state with hardware programming side effects after the stream is already part of `dc->current_state`. It is also where sink capabilities are translated into stream-local audio/timing defaults and where stream IDs are assigned.
- Cursor/runtime notes: cursor programming walks all `pipe_ctx` entries for the stream, supports DMUB cursor offload when enabled, temporarily disables idle optimizations around updates, and can trigger DRR/manual trigger behavior. `dc_stream_check_cursor_attributes` also enforces SubVP-related HW cursor SRAM limits if the backend exposes `get_max_hw_cursor_size`.
- Writeback/metadata notes: writeback mutates `stream->writeback_info[]`, then forces bandwidth recalculation before calling hardware enable/update/disable hooks. Dynamic metadata programming is only allowed for HDMI/DP streams and requires both a valid current pipe and `program_dmdata_engine`.
- Risks: `dc_copy_stream` uses `kmemdup`, then replaces `update_scratch`; any other self-referential fields would need similar treatment. Many runtime functions assume the stream exists in `dc->current_state`; if topology changes underneath, they silently do nothing or return default values. The flicker helpers use integer interpolation and a fixed-size luminance table, so edge behavior depends on data validity and table monotonicity.
- Study notes: separate this file mentally into three areas: object construction from sink EDID, runtime programming paths that operate on current pipes, and luminance/flicker heuristics. The latter is self-contained and easier to study independently from the resource code.
