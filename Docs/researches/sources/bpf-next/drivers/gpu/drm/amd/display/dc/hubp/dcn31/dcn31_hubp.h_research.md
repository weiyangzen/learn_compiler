# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubp/dcn31/dcn31_hubp.h

Source group: `group-001425-57f6994174d6`
Grouped report: `Docs/researches/groups/group-001425-57f6994174d6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubp/dcn31/dcn31_hubp.h`
Purpose: DCN3.1 HUBP header that defines the expanded field inventory and declares the small set of DCN3.1-specific entry points.

Important symbols/configuration: `HUBP_MASK_SH_LIST_DCN31` is a full register-field manifest. Compared with DCN3.0, visible additions include `HUBP_UNBOUNDED_REQ_MODE`, `HUBP_SOFT_RESET`, `CURSOR_REQ_MODE`, and `HUBP_SEG_ALLOC_ERR_STATUS`. Prototypes expose `hubp31_construct`, `hubp31_soft_reset`, `hubp31_set_unbounded_requesting`, `hubp31_program_extended_blank_value`, and `hubp31_get_det_config_error`.

Dependencies/integration: Includes `dcn20`, `dcn21`, and `dcn30` HUBP headers, showing direct inheritance from earlier generations. This header feeds the shift/mask structs used by `dcn31_hubp.c`.

Risks/study notes: Like the DCN3.0 header, this is register-schema glue. Any mismatch between this macro list and the actual `hubp_funcs` usage will surface only at runtime through incorrect register field accesses.
