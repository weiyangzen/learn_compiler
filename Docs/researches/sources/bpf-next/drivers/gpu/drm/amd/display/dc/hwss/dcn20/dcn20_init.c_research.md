# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn20/dcn20_init.c

Source group: `group-001428-29042cce4c85`
Grouped report: `Docs/researches/groups/group-001428-29042cce4c85_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hwss/dcn20/dcn20_init.c`
- Purpose: defines the DCN2.0 hardware sequencer vtable wiring. `dcn20_hw_sequencer_construct()` installs public `dc->hwss` callbacks and private `dc->hwseq->funcs`.
- Important symbols: `dcn20_funcs` mixes DCN2.0-specific handlers (`dcn20_update_plane_addr`, `dcn20_enable_stream`, `dcn20_prepare_bandwidth`, writeback, DMData, VM/sys ctx, GSL flip control) with reused DCN1.0/DCE110 functions.
- Dependencies/integration: pulls implementations from `dce110`, `dcn10`, and `dcn20` hwseq layers; this file is glue, not logic-heavy. Integration point is the `struct dc` constructor path for ASIC-specific hw sequencing.
- Risks/study notes: behavior depends entirely on correct function-pointer composition. A few entries are explicitly `NULL` (`apply_ctx_for_surface`), so callers must tolerate missing hooks. This file is useful as the feature map for DCN2.0 capabilities.
