# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubp/dcn201/dcn201_hubp.h

Source group: `group-001424-2f8fc7a53c29`
Grouped report: `Docs/researches/groups/group-001424-2f8fc7a53c29_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubp/dcn201/dcn201_hubp.h`
- Purpose: declares the reduced DCN201 register map and per-instance object used by `dcn201_hubp.c`.
- Important symbols/configuration: `HUBP_REG_LIST_DCN201`, `HUBP_MASK_SH_LIST_DCN201`, `DCN201_HUBP_REG_VARIABLE_LIST`, `DCN201_HUBP_REG_FIELD_VARIABLE_LIST`, and `struct dcn201_hubp`.
- Dependencies/integration: includes both DCN10 and DCN20 headers because the implementation is a hybrid; its register/mask lists are a subset of the richer DCN2 definitions.
- Risks/study notes: compared with DCN20, VM system aperture default registers and several extended controls are absent from the visible list, matching the lighter implementation and making helper reuse selection important.
