# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubp/dcn31/dcn31_hubp.c

Source group: `group-001425-57f6994174d6`
Grouped report: `Docs/researches/groups/group-001425-57f6994174d6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubp/dcn31/dcn31_hubp.c`
Purpose: Minimal DCN3.1 HUBP implementation layer. It mainly customizes a few new controls and assembles the `hubp_funcs` vtable by reusing DCN3.0/DCN2.x routines.

Important symbols/configuration: `hubp31_set_unbounded_requesting` enables `HUBP_UNBOUNDED_REQ_MODE` and forces `CURSOR_REQ_MODE = 1`; `hubp31_soft_reset` toggles `HUBP_SOFT_RESET`; `hubp31_program_extended_blank` writes `MIN_DST_Y_NEXT_START`; `hubp31_get_det_config_error` reads `HUBP_SEG_ALLOC_ERR_STATUS`. `dcn31_hubp_funcs` maps most operations to `hubp3_*`, `hubp2_*`, and `hubp1_*` helpers. `hubp31_construct` fills the base object and ids.

Dependencies/integration: Depends on `reg_helper.h` register macros plus inherited HUBP helpers declared in earlier-generation headers. Integration role is mostly vtable selection for DCN3.1 hardware blocks.

Risks/study notes: This layer adds little logic of its own, so behavioral changes mostly come from register field availability and vtable wiring. The unconditional cursor request mode change in unbounded mode is a notable policy decision that affects bandwidth/prefetch timing.
