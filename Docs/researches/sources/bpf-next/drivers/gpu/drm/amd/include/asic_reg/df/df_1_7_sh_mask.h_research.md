# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/df/df_1_7_sh_mask.h

Source group: `group-001468-4c66133c0db4`
Grouped report: `Docs/researches/groups/group-001468-4c66133c0db4_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/df/df_1_7_sh_mask.h`
- Purpose: bitfield layout for the DF 1.7 registers exposed by the offset header.
- Important symbols: `FabricConfigAccessControl__CfgRegInstAccEn`, `__CfgRegInstAccRegLock`, `__CfgRegInstID`; `DF_PIE_AON0_DfGlobalClkGater__MGCGMode`; `DF_CS_AON0_DramBaseAddress0` fields for range validity, legacy MMIO hole, interleave count/select, and base address; `DF_CS_AON0_CoherentSlaveModeCtrlA0__ForceParWrRMW`.
- Dependencies/integration: intended for shift/mask composition around addresses from `df_1_7_offset.h`; the `DramBaseAddress0` fields are especially central to memory map setup.
- Risks/study notes: address and interleave fields are packed and hardware-specific; off-by-one shifts or using the wrong generation’s `IntLvNumChan` layout would corrupt memory aperture programming.
