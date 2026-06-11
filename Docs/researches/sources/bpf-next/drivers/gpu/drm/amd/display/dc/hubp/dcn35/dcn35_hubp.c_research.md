# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubp/dcn35/dcn35_hubp.c

Source group: `group-001425-57f6994174d6`
Grouped report: `Docs/researches/groups/group-001425-57f6994174d6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubp/dcn35/dcn35_hubp.c`
Purpose: DCN3.5 HUBP specialization focused on fine-grain clock gating and a local pixel-format programming path.

Important symbols/configuration: `hubp35_set_fgcg` toggles `HUBP_FGCG_REP_DIS`; `hubp35_init` calls `hubp3_init` then applies debug-controlled fine-grain clock gating; `hubp35_program_pixel_format` maps `enum surface_pixel_format` values to hardware `SURFACE_PIXEL_FORMAT` encodings and updates HUBPRET crossbar ordering for ABGR vs ARGB-like layouts; `hubp35_program_surface_config` sequences DCC, tiling, size, rotation, and pixel-format programming. `dcn35_hubp_funcs` mostly reuses earlier helpers.

Dependencies/integration: Uses `dcn35_hubp.h` for widened shift/mask types and still relies on `hubp3_*`, `hubp2_*`, `hubp31_*` helpers. It is the generation-specific override point for programming format encodings.

Risks/study notes: The format switch is manually encoded with numeric register values; mistakes here would surface as corrupted pixel interpretation. The duplicated format table reappears in DCN4.2, so divergence risk is real.
