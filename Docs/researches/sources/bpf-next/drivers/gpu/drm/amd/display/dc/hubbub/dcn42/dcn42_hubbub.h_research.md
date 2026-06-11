# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubbub/dcn42/dcn42_hubbub.h

Source group: `group-001423-680a923c5e7c`
Grouped report: `Docs/researches/groups/group-001423-680a923c5e7c_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubbub/dcn42/dcn42_hubbub.h`
- Purpose: DCN4.2 declaration header for register lists, mask tables, and constructor.
- Important symbols/configuration: defines `DCN42_CRB_SIZE_KB 1792`, `DCN42_DEFAULT_DET_SIZE 320`, `DCN42_CRB_SEGMENT_SIZE_KB 64`. `HUBBUB_REG_LIST_DCN42` enumerates a broad DCN4.2 register set including A/B/C/D urgency/stutter/pstate/usr/Z8 banks and DCHVM. `HUBBUB_MASK_SH_LIST_DCN4_2` extends DCN32 masks with DCN35/401/42-specific bits such as deep-sleep force control and `URGENT_ZERO_SIZE_REQ_EN`.
- Dependencies: includes `dcn32/dcn32_hubbub.h`; the implementation then mixes in helpers from dcn31/32/35/401.
- Integration role: hardware-description layer for the DCN42 ops table and constructor.
- Risks/study notes: the mask list is very large and includes repeated groups inherited from older generations, so auditing field coverage versus actual C usage is worthwhile when debugging register-table mismatches.
