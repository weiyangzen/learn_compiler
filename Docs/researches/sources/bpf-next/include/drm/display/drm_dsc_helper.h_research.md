# Research: sources/bpf-next/include/drm/display/drm_dsc_helper.h

Source group: `group-003715-d7326e44f6c5`
Grouped report: `Docs/researches/groups/group-003715-d7326e44f6c5_research.md`

## `sources/bpf-next/include/drm/display/drm_dsc_helper.h`
- Purpose: helper API for computing DSC constants, RC parameters, PPS packing, and debug dumping.
- Important symbols: `enum drm_dsc_params_type` selects canned parameter sets (`1_2_444`, legacy `1_1_PRE_SCR`, `1_2_422`, `1_2_420`). Exported helpers cover PPS header init, RC buffer sizing, constant population, threshold setup, RC parameter computation, and config dumping.
- Dependencies/integration: pure helper layer on top of `drm_dsc.h`; intended for encoder drivers that need a valid DSC config/PPS.
- Risks: correctness depends on choosing the right `drm_dsc_params_type` for the transport/colorspace. The API exposes many stepwise mutators, so callers must follow the expected setup order.
- Study notes: this header is the procedural counterpart to `drm_dsc.h`; use it to turn a partially filled `drm_dsc_config` into a packed PPS.
