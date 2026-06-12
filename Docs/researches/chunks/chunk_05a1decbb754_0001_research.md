# Chunk Research: chunk_05a1decbb754_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_2_sh_mask.h`
Line range: 1-4518

## Scope

This chunk is the first 4,518 lines of a generated-style AMD SMU 7.1.2 register field mask header. It contains the file license, the opening include guard, and C preprocessor `#define` constants only. No functions, structs, enums, inline helpers, executable statements, or closing `#endif` are present in this range.

The exported macro pattern is the standard AMD register-field API:

- `REGISTER__FIELD_MASK` gives the bit mask for a register field.
- `REGISTER__FIELD__SHIFT` gives the low bit position for that field.

These constants are paired with register-address constants from `sources/linux/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_2_d.h`, such as `mmGCK_SMC_IND_DATA`, `ixCG_SPLL_FUNC_CNTL`, `mmSMC_MESSAGE_0`, and thermal/fan/DPM table addresses.

## APIs And Data Defined

The chunk exports compile-time bitfield metadata for several SMU hardware areas.

Clock, PLL, and bypass control fields appear near the start of the file. These include GCK/SMC indirect index/data fields, DCLK/VCLK/ECLK/ACLK divider and direct-control fields, DFS bypass selectors for ECLK/LCLK/EVCLK/DCLK/VCLK/DISPCLK/DPREFCLK/ACLK/ADIVCLK/PSPCLK/SAMCLK/SCLK, SPLL function/status/control fields, spread-spectrum fields, MPLL bypass clock selection, clock-pin controls, thermal clock controls, miscellaneous clock controls, PLL test controls, and ADFS clock bypass controls.

SMC and SMU indirect access and mailbox fields are defined next. The chunk covers `SMC_IND_INDEX/DATA`, indexed `SMC_IND_INDEX_0` through `SMC_IND_INDEX_7`, `SMC_IND_ACCESS_CNTL` auto-increment bits for index windows 0-15, `SMC_MESSAGE_0` through `SMC_MESSAGE_11`, matching `SMC_RESP_*`, and `SMC_MSG_ARG_0` through `SMC_MSG_ARG_11`. It also defines SMU syscon reset/clock/misc fields, `SMC_SYSCON_MSG_ARG_0`, program counter `SMC_PC_C`, and scratch value `SMC_SCRATCH9`.

GPIO pad fields cover software interrupt status, pad strength, mask/output-enable/value registers, pin straps 0-30, interrupt status/ack/enable/type/polarity fields, external trigger selection/clear/read fields, receiver select, pull-up enable, and pull-down enable.

RCU, fuse, firmware, and feature-status fields describe boot/reset and platform configuration state. Visible groups include `RCU_UC_EVENTS`, `RCU_MISC_CTRL`, virtual reset request fields, RCU/SMU/GIO/test/harvest fuse fields, `SMU_MAIN_PLL_OP_FREQ`, `SMU_STATUS`, `SMU_FIRMWARE`, `SMU_INPUT_DATA`, `SMU_EFUSE_0`, `FIRMWARE_FLAGS`, TDC status/current/VRM limit fields, and `FEATURE_STATUS` bits for SCLK/MCLK/LCLK/UVD/VCE/ACP/SAMU/PCIe DPM, BAPM, LPMX, NBDPM, LHTC, voltage controller, TDC limiting, GPU CAC, AVS, SPMI, and forced DPM modes.

The largest portion of the chunk is the SMU DPM table map, `DPM_TABLE_1` through `DPM_TABLE_490`. These macros flatten a firmware-facing power-management table into 32-bit register/table-word fields. The visible subgroups include PID controller parameters, system flags, VR configuration, SMIO patterns, VDDC/VDDGFX/VDDCI/MVDD level counts and voltage tables, BAPM leakage/VID tables, graphics DPM levels 0-7, memory ACPI and memory DPM levels, link levels 0-7, ACPI level fields, UVD/VCE/ACP/SAMU levels, clock divisors, spread-spectrum payloads, activity thresholds, watermark and hysteresis fields, clock-stretcher tables, and related reserved/padding words.

Memory-controller and fan/soft-register tables are also mapped. The chunk defines `MCARB_DRAM_TIMING_TABLE_1` through `MCARB_DRAM_TIMING_TABLE_96`, `MC_REGISTERS_TABLE_1` through `MC_REGISTERS_TABLE_81`, `FAN_TABLE_1` through `FAN_TABLE_9`, `SOFT_REGISTERS_TABLE_1` through `SOFT_REGISTERS_TABLE_30`, and `PM_FUSES_1` through `PM_FUSES_15`.

Later fields expose status and thermal/fan hardware state: `SMU_PM_STATUS_0` through `SMU_PM_STATUS_127`, thermal interrupt enable/control/status registers, thermal control/status/interrupt threshold fields, multiple thermal sensor control/status, fan duty/tachometer controls, thermal strap fields, and TMON sensor readout data. The chunk ends after defining only the `Z` mask and shift for `THM_TMON1_RDIL5_DATA`.

## Control Flow

There is no runtime control flow in this chunk. It is pure preprocessor data consumed by other driver code.

The control-flow pattern enabled by these macros is indirect:

1. A driver includes `smu_7_1_2_d.h` for register addresses and this header for field masks/shifts.
2. Code selects a register directly, through an SMC indirect index/data pair, or through a table abstraction.
3. Register helper macros or command-table entries combine a field mask, field shift, and value.
4. The resulting value is written to MMIO/indirect hardware registers, or a readback value is decoded.

Examples visible in the tree include BACO command tables using `mmGCK_SMC_IND_INDEX`, `mmGCK_SMC_IND_DATA`, `ixCG_SPLL_FUNC_CNTL`, `CG_SPLL_FUNC_CNTL__SPLL_BYPASS_EN_MASK`, `CG_SPLL_STATUS__SPLL_CHG_STATUS_MASK`, and related clock/PLL fields. SMU manager code also uses the same macro naming convention through indirect field helpers such as `PHM_READ_VFPF_INDIRECT_FIELD` and direct SMC message register writes.

## State And Data Effects

The chunk itself has no mutable C state and performs no reads or writes. Its constants describe mutable state in SMU, clock, PLL, fuse, GPIO, thermal, fan, memory-controller, and power-management firmware tables.

Important state surfaces represented in this range include:

- Clock programming state for DCLK, VCLK, ECLK, ACLK, SPLL, MPLL bypass, clock pins, thermal clocks, deep-sleep clocks, and DFS/ADFS bypasses.
- SMC/SMU mailbox and indirect access state, including message IDs, responses, arguments, auto-increment behavior, syscon reset/clock state, firmware-load controls, and scratch/program-counter visibility.
- Platform and fuse-derived state for disabled blocks, revision/strap data, harvest data, IOMMU/VCE/UVD/ACP/DC disable flags, reset behavior, debug disable flags, and test/repair controls.
- Firmware power-management state through DPM, BAPM, voltage, clock, memory, PCIe link, multimedia-engine, fan, soft-register, PM fuse, and status table entries.
- Runtime thermal/fan state through interrupt thresholds, thermal status, fan duty/PWM controls, tachometer period, thermal straps, and TMON sensor data.

Incorrect values in this header would not corrupt local memory, but would change how consuming code programs hardware or decodes hardware state.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_2_d.h` supplies the matching `mm...` and `ix...` address macros for this mask header. This chunk cannot identify absolute register addresses without that companion header.
- Direct includes found in this tree are `sources/linux/drivers/gpu/drm/amd/pm/powerplay/smumgr/tonga_smumgr.c`, `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/tonga_baco.c`, `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu7_baco.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/uvd_v5_0.c`, and `sources/linux/drivers/gpu/drm/amd/amdgpu/vce_v3_0.c`.
- Consumer code depends on common AMDGPU/PowerPlay register helpers and command-table conventions that expect exact macro names in the `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` forms.
- Same-family SMU headers such as `smu_7_1_0_sh_mask.h`, `smu_7_1_1_sh_mask.h`, `smu_7_1_3_sh_mask.h`, `smu_7_0_0_sh_mask.h`, and `smu_7_0_1_sh_mask.h` provide similar contracts for nearby ASIC revisions, but this file is the SMU 7.1.2-specific map.
- The chunk includes no type definitions for the DPM, fan, soft-register, or fuse tables. The semantic table layout is inferred from generated macro names and must be reconciled with firmware/table definitions elsewhere in the driver if field meaning or units are needed.

## Risks And Invariants

- Numeric fidelity is the core invariant. A wrong mask or shift can silently set, clear, wait on, or decode the wrong hardware bit.
- Macro spelling is API surface. Token-pasting helpers and generated command/table definitions can break if a register or field macro is renamed even when the numeric value is unchanged.
- Register/table instance suffixes must remain aligned. Families such as `SMC_MESSAGE_*`, `SMC_RESP_*`, `SMC_MSG_ARG_*`, `DPM_TABLE_*`, `SMU_PM_STATUS_*`, `MCARB_DRAM_TIMING_TABLE_*`, `MC_REGISTERS_TABLE_*`, and TMON readout registers are position-sensitive.
- Many table fields are full-width `0xffffffff` payloads while others pack multiple 8-bit or 16-bit fields into one word. Consumers must use the defined masks rather than assume uniform field widths.
- Some fields represent write-one/ack/clear or handshake-like hardware behavior, including interrupt status ack fields, SPLL change/status fields, thermal interrupt set/clear bits, and external trigger clear/read bits. Misusing these masks can affect device state, not just readback interpretation.
- The header is generated-style hardware contract data. Manual edits risk divergence from the authoritative register database, from sibling ASIC revisions, and from the matching address header.
- The requested range starts at the opening of the file but ends mid-register group. Chunk-local completeness checks must account for the missing fields immediately after line 4518.

## Unresolved Cross-Chunk References

- The closing `#endif` for `SMU_7_1_2_SH_MASK_H` is outside this chunk because the full file has 5,838 lines.
- `THM_TMON1_RDIL5_DATA` is split by the requested boundary. Lines 4517-4518 define `Z_MASK` and `Z__SHIFT`; lines 4519-4522 in the next chunk define the same register's `VALID` and `TEMP` fields.
- Thermal sensor data continues after this chunk with the rest of `THM_TMON1_RDIL*`, likely additional `THM_TMON1_RDIR*`, and later thermal monitor groups. This chunk cannot provide the full thermal sensor readout map.
- The companion address header `smu_7_1_2_d.h` and enum header `smu_7_1_2_enum.h` are outside this chunk. Address values, enumerated field values, and legal programming values cannot be fully derived from this mask-only slice.
- Runtime behavior for BACO, SMU messaging, DPM table updates, fan control, thermal interrupt handling, and UVD/VCE users is implemented in other source files. This chunk shows the field contract those paths use, not the policy or sequencing logic itself.
