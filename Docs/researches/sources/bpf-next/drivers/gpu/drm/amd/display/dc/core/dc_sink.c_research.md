# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/core/dc_sink.c

Source group: `group-001386-634ae94bfc2a`
Grouped report: `Docs/researches/groups/group-001386-634ae94bfc2a_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/core/dc_sink.c`

- Purpose: minimal lifetime and construction layer for `struct dc_sink`.
- Important symbols/configuration: `dc_sink_construct`, `dc_sink_create`, `dc_sink_retain`, `dc_sink_release`, private `dc_sink_free`.
- Dependencies: requires a valid `dc_link` from `dc_sink_init_data`; uses `kref` for ownership and stores `link`, `ctx`, signal/audio-dongle limits, and `dc_container_id`.
- Integration role: sink objects are the endpoint-side anchor that streams retain. `dc_stream_construct` later copies sink-derived EDID/audio/panel-patch data into `dc_stream_state`.
- Risks: sink IDs come from `link->ctx->dc_sink_id_count` and are monotonically incremented without wrap handling here. `dc_container_id` is heap-owned and always freed in `dc_sink_free`, so external code must not alias/free it independently.
- Study notes: this file is intentionally small; the key thing to remember is that sink identity/lifetime is refcounted separately from streams, and stream creation assumes sink fields are already normalized.
