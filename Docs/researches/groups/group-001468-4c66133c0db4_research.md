## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/df/df_1_7_default.h`
- Purpose: minimal DF 1.7 default-value header; it defines the reset/default value for one register only.
- Important symbols: `mmFabricConfigAccessControl_DEFAULT` is `0x00000000`, implying the fabric config access control register starts with all exposed bits cleared.
- Dependencies/integration: meant to pair with the DF 1.7 offset and shift/mask headers in the same directory so callers can locate the register, compose fields, and compare against the default.
- Risks/study notes: coverage is intentionally tiny; code that assumes more DF 1.7 defaults exist in this header will fail or silently hardcode values elsewhere.

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/df/df_1_7_offset.h`
- Purpose: register address map for a small DF 1.7 subset.
- Important symbols: `mmFabricConfigAccessControl`, `mmDF_PIE_AON0_DfGlobalClkGater`, `mmDF_CS_AON0_DramBaseAddress0`, and `mmDF_CS_AON0_CoherentSlaveModeCtrlA0`, each with a `_BASE_IDX` of `0`.
- Dependencies/integration: consumers combine these offsets with MMIO/SMN access helpers and with `df_1_7_sh_mask.h` field macros to read or program fabric configuration, clock gating, DRAM base mapping, and coherent-slave behavior.
- Risks/study notes: small naming differences across DF generations matter; `DF_CS_AON0_*` in 1.7 later becomes `DF_CS_UMC_AON0_*` in newer headers, so version mixups would target the wrong registers or wrong semantics.

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/df/df_1_7_sh_mask.h`
- Purpose: bitfield layout for the DF 1.7 registers exposed by the offset header.
- Important symbols: `FabricConfigAccessControl__CfgRegInstAccEn`, `__CfgRegInstAccRegLock`, `__CfgRegInstID`; `DF_PIE_AON0_DfGlobalClkGater__MGCGMode`; `DF_CS_AON0_DramBaseAddress0` fields for range validity, legacy MMIO hole, interleave count/select, and base address; `DF_CS_AON0_CoherentSlaveModeCtrlA0__ForceParWrRMW`.
- Dependencies/integration: intended for shift/mask composition around addresses from `df_1_7_offset.h`; the `DramBaseAddress0` fields are especially central to memory map setup.
- Risks/study notes: address and interleave fields are packed and hardware-specific; off-by-one shifts or using the wrong generation’s `IntLvNumChan` layout would corrupt memory aperture programming.

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/df/df_3_6_default.h`
- Purpose: DF 3.6 default-value header for `mmFabricConfigAccessControl`.
- Important symbols: `mmFabricConfigAccessControl_DEFAULT` remains `0x00000000`, matching the visible DF 1.7 default.
- Dependencies/integration: pairs with DF 3.6 offset/mask tables; useful as a baseline when code wants to preserve default fabric access state before enabling indirect config access.
- Risks/study notes: the matching default does not imply the full register map is identical across generations; only this one register’s reset value is exposed here.

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/df/df_3_6_offset.h`
- Purpose: broader DF 3.6 register map, including control registers, DRAM mapping registers, fabric indirect access registers, performance monitor registers, and hardware assert masks.
- Important symbols: `mmFabricConfigAccessControl`, `mmDF_PIE_AON0_DfGlobalClkGater`, `mmDF_CS_UMC_AON0_DfGlobalCtrl`, `mmDF_CS_UMC_AON0_DramBaseAddress0`, `mmDF_GCM_AON0_DramMegaBaseAddress0`; SMN perfmon address pairs `smnPerfMonCtlLo/Hi[0..7]` and `smnPerfMonCtrLo/Hi[0..7]`; indirect access triplet `smnDF_PIE_AON_FabricIndirectConfigAccessAddress3/DataLo3/DataHi3`; `smnDF_CS_UMC_AON0_DramBaseAddress0` and `...LimitAddress0`; hardware assert masks `mmDF_CS_UMC_AON0_HardwareAssertMaskLow` and `mmDF_NCS_PG0_HardwareAssertMaskHigh`.
- Dependencies/integration: this header supports multiple integration paths visible from naming alone: direct MMIO-style `mm*` access, SMN-style `smn*` access, perf monitoring, indirect fabric config transactions, DRAM aperture setup, and hardware assert masking.
- Risks/study notes: this file mixes `mm` and `smn` namespaces plus different address scales; consumers must know which bus/accessor each macro expects. The offset map also spans several functional blocks, so copy/paste errors between blocks are an obvious maintenance hazard.

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/df/df_3_6_sh_mask.h`
- Purpose: field definitions for the DF 3.6 registers listed above.
- Important symbols: fabric access control fields mirror older DF; `DF_CS_UMC_AON0_DfGlobalCtrl` exposes three global hash interleave control bits for `64K`, `2M`, and `1G`; `DF_CS_UMC_AON0_DramBaseAddress0` defines DRAM aperture fields and includes both the standard `IntLvNumChan` mask and an `ALDEBARAN_*` variant; `DF_CS_UMC_AON0_DramLimitAddress0` encodes destination fabric ID, `AllowReqIO`, and limit address; both hardware assert mask registers define 32 one-bit masks each.
- Dependencies/integration: this is the semantic layer for DF 3.6 register programming. The Aldebaran-specific alternate mask is the most notable visible integration hook because it shows model-specific interpretation inside one DF generation family.
- Risks/study notes: the alternate `ALDEBARAN_DF_CS_UMC_AON0_DramBaseAddress0__IntLvNumChan_MASK` is a direct version/subtarget trap; using the generic mask on Aldebaran-class hardware would misdecode or misprogram channel interleave. The large hardware-assert bit tables are repetitive and easy to misuse without helper macros.

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/df/df_4_15_offset.h`
- Purpose: a very narrow DF 4.15 offset header exposing one register.
- Important symbols: `regNCSConfigurationRegister1` at `0x0901` with `_BASE_IDX` `4`.
- Dependencies/integration: requires the companion mask header to interpret fields; naming suggests access through a newer `reg*` convention rather than older `mm*`.
- Risks/study notes: the base index changed from older visible DF headers (`0`/`4` depending block), so callers must not blindly reuse accessor setup from another generation.

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/df/df_4_15_sh_mask.h`
- Purpose: single-field bit definition for DF 4.15 `NCSConfigurationRegister1`.
- Important symbols: `NCSConfigurationRegister1__DisIntAtomicsLclProcessing__SHIFT` is `0x3`; mask is `0x0003FFF8L`, so the field spans many bits rather than a single enable.
- Dependencies/integration: complements `df_4_15_offset.h` and is likely used when configuring internal atomic local-processing disable behavior in NCS logic.
- Risks/study notes: the field name reads like a boolean but the mask covers a wide bit range, so code should not assume a one-bit flag; this is a good candidate for helper macros or enums in consuming code.

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/df/df_4_3_offset.h`
- Purpose: DF 4.3 offset header for the low/high halves of hardware assert mask registers.
- Important symbols: `regDF_CS_UMC_AON0_HardwareAssertMaskLow` and `regDF_NCS_PG0_HardwareAssertMaskHigh`, both with `_BASE_IDX` `4`.
- Dependencies/integration: pairs naturally with `df_4_3_sh_mask.h`; visible continuity with DF 3.6 suggests later hardware retained the same logical assert-mask split while changing naming/paging conventions.
- Risks/study notes: only offsets are provided here; any consumer expecting broader DF 4.3 coverage from this header alone will be incomplete.

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/df/df_4_3_sh_mask.h`
- Purpose: bitfield table for the DF 4.3 low/high hardware assert mask registers.
- Important symbols: `DF_CS_UMC_AON0_HardwareAssertMaskLow__HWAssertMsk0..31` and `DF_NCS_PG0_HardwareAssertMaskHigh__HWAssertMsk0..31`, each with one-bit shift/mask pairs covering the full 32-bit register.
- Dependencies/integration: this mirrors the DF 3.6 assert-mask layout closely, implying software can likely reuse generic bit-setting logic if it swaps in the correct register names/offsets.
- Risks/study notes: the repetitive definitions are mechanically simple but high-risk for silent copy mistakes; consumers should prefer indexed helper logic over hand-written references to individual mask names.

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_2_0_0_offset.h`
- Purpose: large DPCS 2.0.0 register offset map for DisplayPort/DP Alt Mode control blocks, covering multiple TX instances, their corresponding RDPCS TX PHY/control blocks, common CR address/data windows, and one RX block.
- Important symbols: per-instance `mmDPCSTX[0..5]_DPCSTX_*` control registers; `mmRDPCSTX[0..5]_RDPCSTX_*` control, SRAM, memory power, scratch, PHY control `0..14`, fuse `0..3`, RX load, DMCU DPALT, and DPALT control registers; `mmDPCSSYS_CR[0..5]_DPCSSYS_CR_ADDR/DATA`; RX-side `mmDPCSRX_*` registers. All exposed macros use `_BASE_IDX 2`.
- Dependencies/integration: comments divide the map by `addressBlock` and base address, showing a replicated hardware layout where each lane/port instance occupies a fixed stride. Consuming display code can use these macros for link bring-up, PHY programming, clock control, debug, interrupt handling, memory power management, and sideband CR accesses.
- Risks/study notes: this file is offset-only, so safe use depends on field definitions from elsewhere. The repeating per-instance structure is useful for studying register stride patterns, but it also makes port-indexing bugs likely. Some addresses are intentionally shared across differently named views, such as `mmRDPCSTX0_RDPCS_TX_CR_ADDR` and `mmDPCSSYS_CR0_DPCSSYS_CR_ADDR`, so code must understand when aliases represent the same underlying register window.
