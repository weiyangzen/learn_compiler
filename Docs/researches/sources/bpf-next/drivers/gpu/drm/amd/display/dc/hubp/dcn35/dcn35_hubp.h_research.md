# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubp/dcn35/dcn35_hubp.h

Source group: `group-001425-57f6994174d6`
Grouped report: `Docs/researches/groups/group-001425-57f6994174d6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubp/dcn35/dcn35_hubp.h`
Purpose: DCN3.5 HUBP header for the extra FGCG field and the widened shift/mask types needed by `dcn35_hubp.c`.

Important symbols/configuration: `HUBP_MASK_SH_LIST_DCN35` extends `HUBP_MASK_SH_LIST_DCN32` with `HUBP_FGCG_REP_DIS`; `DCN35_HUBP_REG_FIELD_VARIABLE_LIST` wraps `DCN32_HUBP_REG_FIELD_VARIABLE_LIST(type)` and adds the new field; `struct dcn35_hubp2_shift` and `struct dcn35_hubp2_mask` are specialized type carriers. Prototypes expose `hubp35_construct`, `hubp35_set_fgcg`, `hubp35_program_pixel_format`, `hubp35_program_surface_config`, and `hubp35_init`.

Dependencies/integration: Includes `dcn31` and `dcn32` HUBP headers. It is a type-level extension rather than a new object model.

Risks/study notes: The cast-heavy use in `dcn35_hubp.c` means type alignment between the generic and specialized shift/mask structs matters. This header is the contract making that cast possible.
