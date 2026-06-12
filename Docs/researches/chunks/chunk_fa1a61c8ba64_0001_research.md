# Chunk Research: chunk_fa1a61c8ba64_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_3_sh_mask.h`
Line range: 1-4613

## Scope

This chunk is the first 4,613 lines of the generated-style SMU 7.1.3 register field mask header. It contains the file license block, include guard start, and C preprocessor constants only. There are no functions, structs, enums, inline helpers, runtime branches, or storage definitions in this range.

The visible API is a large set of `#define` constants following the AMD register-header convention: `REGISTER__FIELD_MASK` defines the bit mask for a hardware field, and `REGISTER__FIELD__SHIFT` defines its low-bit shift. Consumers combine these constants with register-address definitions from `smu_7_1_3_d.h` and register helper macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, or direct mask operations.

## APIs And Data Defined

The chunk exports compile-time bitfield metadata for several SMU, clock, power, thermal, and table register families:

- Header identity and guard: `SMU_7_1_3_SH_MASK_H` starts at line 25 and remains open past this chunk.
- Clock and PLL control fields: `GCK_SMC_IND_*`, `GCK_MCLK_FUSES`, `CG_DCLK/VCLK/ECLK/ACLK/MCLK_*`, `GCK_DFS_BYPASS_CNTL`, `CG_SPLL_FUNC_CNTL*`, `SPLL_CNTL_MODE`, `CG_SPLL_SPREAD_SPECTRUM*`, `MPLL_BYPASSCLK_SEL`, clock pin controls, thermal clock selection, miscellaneous clock controls, PLL test controls, and `GCK_ADFS_CLK_BYPASS_CNTL1`.
- SMC/SMU indirect access and mailbox fields: `SMC_IND_INDEX/DATA`, indexed `SMC_IND_INDEX_0..7` and `SMC_IND_DATA_0..7`, `SMC_IND_ACCESS_CNTL` auto-increment bits, `SMC_MESSAGE_0..11`, `SMC_RESP_0..11`, `SMC_MSG_ARG_0..11`, SMU indirect mirrors `SMU_IND_INDEX_0..7`, `SMU_IND_DATA_0..7`, and `SMU_SMC_IND_INDEX/DATA`.
- SMC syscon and scratch fields: reset, clock, wake-on-IRQ, miscellaneous, message argument, program counter, and scratch definitions such as `SMC_SYSCON_RESET_CNTL`, `SMC_SYSCON_CLOCK_CNTL_*`, `SMC_SYSCON_MISC_CNTL`, `SMC_SYSCON_MSG_ARG_0`, `SMC_PC_C`, and `SMC_SCRATCH9`.
- GPIO pad fields: pad software interrupt status, pad strength, mask/A/enable/output registers, pin straps 0-30, interrupt status/ack/enable/type/polarity, external trigger controls, receiver select, pull-up, and pull-down fields.
- Reset/fuse/status fields: `RCU_UC_EVENTS`, `RCU_MISC_CTRL`, `RCU_VIRT_RESET_REQ`, `CC_RCU_FUSES`, `CC_SMU_MISC_FUSES`, `CC_SCLK_VID_FUSES`, GIO/IOC fuses, test efuse fields, ID straps, fuse-control fields, harvest fuses, SMU firmware/status/input/efuse fields, firmware flags, TDC status/averages/limits, and `FEATURE_STATUS`.
- Memory-controller arbitration table fields: `MCARB_DRAM_TIMING_TABLE_1..96` serialize repeated entries for DRAM timing, timing2, padding, and burst-time values.
- Dynamic power management table fields: `DPM_TABLE_1..440` cover graphics, memory, link, UVD, VCE, ACP, SAMU, ULV, SMIO, boot levels, thermal/voltage intervals, BAPM coefficients, temperature/voltage limits, clock-stretcher data, and related policy-table fields.
- Soft register and PM fuse table fields: `SOFT_REGISTERS_TABLE_1..30` and `PM_FUSES_1..15` describe firmware-visible timers, activity averages, enabled-level masks, log buffer addresses, load status, load-line data, TDC/LPML/fan/leakage values, and reserved slots.
- SMU PM status table fields: `SMU_PM_STATUS_0..127` expose full-width `DATA` masks for each 32-bit status slot.
- Thermal and fan/tachometer fields: `CG_THERMAL_INT_*`, `CG_THERMAL_CTRL`, `CG_THERMAL_STATUS`, `CG_MULT_THERMAL_*`, `THM_TMON2_*`, `CG_FDO_CTRL0..2`, `CG_TACH_*`, `CC_THM_STRAPS0`, and many `THM_TMON{0,1,2}_{RDIL,RDIR,INT,DEBUG,STATUS}` fields.
- The chunk ends after the first three macros for `GENERAL_PWRMGT`: `GLOBAL_PWRMGT_EN_MASK`, `GLOBAL_PWRMGT_EN__SHIFT`, and `STATIC_PM_EN_MASK`.

Many definitions describe full 32-bit payload fields with mask `0xffffffff` and shift `0x0`; these are register/table words rather than narrow bitfields. Other definitions pack byte, halfword, or individual enable/status bits into shared 32-bit registers.

## Control Flow

There is no direct control flow in this chunk. The constants affect execution indirectly through driver code that composes or decodes SMU register values:

1. A VI-era AMDGPU or powerplay source includes `smu_7_1_3_d.h` for register addresses and this header for masks and shifts.
2. Driver code reads or writes MMIO/SMC registers using the address macro and a field mask/shift macro pair.
3. Firmware mailbox, DPM table, fuse, thermal, fan, and status handling then depends on the packed bit layout encoded here.

The most important flow implied by the visible definitions is register access sequencing rather than C branching: SMC indirect index/data registers select target addresses, mailbox message/response/argument fields move commands between the host driver and SMU firmware, and DPM/thermal/fuse tables encode state consumed or produced by firmware.

## State And Data Effects

This chunk has no local mutable state and performs no reads or writes. It defines constants for mutable hardware and firmware-visible state:

- Clock/PLL state controls dividers, bypass paths, reset/power/update bits, spread-spectrum parameters, and clock pin muxing.
- SMC/SMU mailbox and indirect-access state controls how the host driver addresses SMU registers and exchanges messages, arguments, and responses.
- Fuse and strap state exposes hardware configuration, feature disablement, revision IDs, harvest data, debug restrictions, and boot-time voltage/frequency IDs.
- DPM table state encodes policy for graphics, memory, PCIe link, UVD, VCE, ACP, SAMU, voltage rails, thermal throttling, BAPM, ULV, SMIO patterns, and boot levels.
- Soft register and PM status slots are firmware communication surfaces for activity averages, enabled DPM levels, DRAM logging addresses, load status, counters, and opaque 32-bit status words.
- Thermal/fan/tachometer state includes interrupt thresholds and status bits, CTF/DPM thermal controls, TMON sensor data, fan duty/ramp parameters, tach period data, and thermal strap controls.

The failure mode for this file is not local memory corruption. A wrong mask, shift, or macro name can cause a consumer to preserve, clear, set, or decode the wrong hardware field, which may break power management, thermal protection, firmware handshakes, clock programming, or fuse interpretation.

## Dependencies

- The matching address header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_3_d.h`; this chunk does not define `mm...` register addresses.
- Direct includes of this header are visible in `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/fiji_baco.c`, `polaris_baco.c`, `sources/linux/drivers/gpu/drm/amd/pm/powerplay/smumgr/fiji_smumgr.c`, `polaris10_smumgr.c`, `vegam_smumgr.c`, `sources/linux/drivers/gpu/drm/amd/pm/powerplay/inc/smu7_common.h`, and `sources/linux/drivers/gpu/drm/amd/amdgpu/uvd_v6_0.c`.
- Some consumers include only `smu_7_1_3_d.h` and use register addresses without this mask header, for example `gfx_v8_0.c` and `mxgpu_vi.c`.
- Common AMDGPU register helper macros and MMIO accessors are external dependencies. They rely on the exact `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` spellings when token pasting field names.
- Adjacent SMU generation headers, such as `smu_7_1_0_sh_mask.h`, contain similar macro families, but the 7.1.3 values and table numbering must be treated as ASIC-specific contract data.

## Risks And Invariants

- Numeric fidelity is the core invariant. Any changed bit value can silently program or read the wrong hardware field.
- Macro spelling is part of the API. Renaming a macro can break token-pasting consumers even if the numeric value is preserved.
- Repeated indexed families must remain aligned. Examples include SMC/SMU indirect register instances, mailbox slots, GPIO pinstrap and interrupt ack bits, MCARB table words, `DPM_TABLE_*` entries, PM status slots 0-127, and thermal sensor RDIL/RDIR arrays.
- Full-width masks are intentional. Consumers must not assume all fields can be shifted into a small integer lane.
- Several fields are safety critical for power and thermal behavior, especially thermal interrupt masks/status, `FEATURE_STATUS`, voltage/frequency DPM fields, fuse disable bits, and `GENERAL_PWRMGT` fields that continue after this chunk.
- This file is generated hardware-description data. Manual edits risk divergence from the hardware register database and from `smu_7_1_3_d.h`.

## Unresolved Cross-Chunk References

- The header guard opened in this chunk is not closed here; the closing `#endif` is after the requested range.
- `GENERAL_PWRMGT` starts at lines 4611-4613 but continues in the next chunk with `STATIC_PM_EN__SHIFT`, thermal-protection controls, ACPI low-voltage and VID controls, counter controls, spread-spectrum enablement, spare fields, and the register's final mask/shift entries.
- Later power-management, voltage, clock, thermal, and fan-control register groups are outside this chunk. Whole-file analysis must merge them with the early clock/SMU/DPM/thermal families summarized here.
- Absolute MMIO addresses and base-index data are outside this file in `smu_7_1_3_d.h`; this chunk alone cannot determine register offsets.
- Runtime programming paths are outside this header. The visible consumers include SMU managers, BACO handlers, common SMU7 powerplay code, and UVD code, but this chunk does not show which subset of the thousands of macros each path uses.
