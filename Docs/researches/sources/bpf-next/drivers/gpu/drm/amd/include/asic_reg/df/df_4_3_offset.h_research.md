# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/df/df_4_3_offset.h

Source group: `group-001468-4c66133c0db4`
Grouped report: `Docs/researches/groups/group-001468-4c66133c0db4_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/df/df_4_3_offset.h`
- Purpose: DF 4.3 offset header for the low/high halves of hardware assert mask registers.
- Important symbols: `regDF_CS_UMC_AON0_HardwareAssertMaskLow` and `regDF_NCS_PG0_HardwareAssertMaskHigh`, both with `_BASE_IDX` `4`.
- Dependencies/integration: pairs naturally with `df_4_3_sh_mask.h`; visible continuity with DF 3.6 suggests later hardware retained the same logical assert-mask split while changing naming/paging conventions.
- Risks/study notes: only offsets are provided here; any consumer expecting broader DF 4.3 coverage from this header alone will be incomplete.
