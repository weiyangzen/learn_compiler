# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/df/df_3_6_default.h

Source group: `group-001468-4c66133c0db4`
Grouped report: `Docs/researches/groups/group-001468-4c66133c0db4_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/df/df_3_6_default.h`
- Purpose: DF 3.6 default-value header for `mmFabricConfigAccessControl`.
- Important symbols: `mmFabricConfigAccessControl_DEFAULT` remains `0x00000000`, matching the visible DF 1.7 default.
- Dependencies/integration: pairs with DF 3.6 offset/mask tables; useful as a baseline when code wants to preserve default fabric access state before enabling indirect config access.
- Risks/study notes: the matching default does not imply the full register map is identical across generations; only this one register’s reset value is exposed here.
