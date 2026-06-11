# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn30/dcn30_vpg.h

Source group: `group-001395-59d8b5212605`
Grouped report: `Docs/researches/groups/group-001395-59d8b5212605_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn30/dcn30_vpg.h`
- Purpose: Declares the DCN3.0 VPG object model and the register/mask/shift metadata needed by register helper macros.
- Important symbols: `DCN30_VPG_FROM_VPG`, `VPG_DCN3_REG_LIST`, `DCN3_VPG_MASK_SH_LIST`, `VPG_DCN3_REG_FIELD_LIST`, `struct dcn30_vpg_{registers,shift,mask}`, and `struct dcn30_vpg`.
- Dependencies/integration: Includes generic `vpg.h`; this header is the ABI between register definition tables elsewhere and the implementation in `dcn30_vpg.c`.
- Risks/study notes: Field lists must stay aligned with the switch cases in the `.c` file. The mask/shift macros hardcode support for 15 generic packet update bits.
