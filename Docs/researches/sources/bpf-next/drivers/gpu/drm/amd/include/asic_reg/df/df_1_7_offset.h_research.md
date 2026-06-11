# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/df/df_1_7_offset.h

Source group: `group-001468-4c66133c0db4`
Grouped report: `Docs/researches/groups/group-001468-4c66133c0db4_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/df/df_1_7_offset.h`
- Purpose: register address map for a small DF 1.7 subset.
- Important symbols: `mmFabricConfigAccessControl`, `mmDF_PIE_AON0_DfGlobalClkGater`, `mmDF_CS_AON0_DramBaseAddress0`, and `mmDF_CS_AON0_CoherentSlaveModeCtrlA0`, each with a `_BASE_IDX` of `0`.
- Dependencies/integration: consumers combine these offsets with MMIO/SMN access helpers and with `df_1_7_sh_mask.h` field macros to read or program fabric configuration, clock gating, DRAM base mapping, and coherent-slave behavior.
- Risks/study notes: small naming differences across DF generations matter; `DF_CS_AON0_*` in 1.7 later becomes `DF_CS_UMC_AON0_*` in newer headers, so version mixups would target the wrong registers or wrong semantics.
