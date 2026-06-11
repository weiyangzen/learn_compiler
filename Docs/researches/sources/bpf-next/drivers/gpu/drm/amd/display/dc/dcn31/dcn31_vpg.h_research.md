# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn31/dcn31_vpg.h

Source group: `group-001395-59d8b5212605`
Grouped report: `Docs/researches/groups/group-001395-59d8b5212605_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn31/dcn31_vpg.h`
- Purpose: Declares DCN31 VPG register/field metadata, adding memory power registers to the DCN30-style VPG surface.
- Important symbols: `VPG_DCN31_REG_LIST` adds `VPG_MEM_PWR`; `DCN31_VPG_MASK_SH_LIST` and `VPG_DCN31_REG_FIELD_LIST` add `VPG_GSP_MEM_LIGHT_SLEEP_DIS`, `VPG_GSP_LIGHT_SLEEP_FORCE`, `VPG_GSP_MEM_PWR_STATE`; `struct dcn31_vpg`.
- Dependencies/integration: Meant for `dcn31_vpg.c` construction and register helper expansion.
- Risks/study notes: Shares the same 15-packet generic update field set as DCN30; low-power fields are the only visible generation delta here.
