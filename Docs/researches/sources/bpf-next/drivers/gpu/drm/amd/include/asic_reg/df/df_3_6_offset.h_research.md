# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/df/df_3_6_offset.h

Source group: `group-001468-4c66133c0db4`
Grouped report: `Docs/researches/groups/group-001468-4c66133c0db4_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/df/df_3_6_offset.h`
- Purpose: broader DF 3.6 register map, including control registers, DRAM mapping registers, fabric indirect access registers, performance monitor registers, and hardware assert masks.
- Important symbols: `mmFabricConfigAccessControl`, `mmDF_PIE_AON0_DfGlobalClkGater`, `mmDF_CS_UMC_AON0_DfGlobalCtrl`, `mmDF_CS_UMC_AON0_DramBaseAddress0`, `mmDF_GCM_AON0_DramMegaBaseAddress0`; SMN perfmon address pairs `smnPerfMonCtlLo/Hi[0..7]` and `smnPerfMonCtrLo/Hi[0..7]`; indirect access triplet `smnDF_PIE_AON_FabricIndirectConfigAccessAddress3/DataLo3/DataHi3`; `smnDF_CS_UMC_AON0_DramBaseAddress0` and `...LimitAddress0`; hardware assert masks `mmDF_CS_UMC_AON0_HardwareAssertMaskLow` and `mmDF_NCS_PG0_HardwareAssertMaskHigh`.
- Dependencies/integration: this header supports multiple integration paths visible from naming alone: direct MMIO-style `mm*` access, SMN-style `smn*` access, perf monitoring, indirect fabric config transactions, DRAM aperture setup, and hardware assert masking.
- Risks/study notes: this file mixes `mm` and `smn` namespaces plus different address scales; consumers must know which bus/accessor each macro expects. The offset map also spans several functional blocks, so copy/paste errors between blocks are an obvious maintenance hazard.
