# Chunk Research: chunk_6e8c6a0cfc59_0001

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_0_sh_mask.h`
Line range: 1-4584

## Scope

This chunk is the first 4,584 lines of the generated AMD SMU 7.1.0 register bitfield mask header. It contains only comments, an include guard, and `#define` constants for register field masks and field shifts. There are no C functions, structs, enums, executable statements, or local variables in this chunk.

The chunk ends in the middle of the `GENERAL_PWRMGT` register field group: `GENERAL_PWRMGT__GPU_COUNTER_ACPI_MASK` and `GENERAL_PWRMGT__GPU_COUNTER_ACPI__SHIFT` are present at lines 4583-4584, while additional `GENERAL_PWRMGT` fields continue after this chunk.

## API Surface

The public API is a flat macro namespace following this pattern:

- `<REGISTER>__<FIELD>_MASK`: bit mask for the field within a 32-bit register value.
- `<REGISTER>__<FIELD>__SHIFT`: right/left shift count for extracting or constructing the field.

The include guard is `SMU_7_1_0_SH_MASK_H`. The companion address header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_0_d.h`, which supplies `mm*` and `ix*` register address macros. This header supplies the bit layout only.

Major macro groups in this chunk:

- Lines 27-301: clock, PLL, clock-pin, thermal clock, miscellaneous clock, and GCK ADFS/DFS masks. Includes `CG_DCLK_CNTL`, `CG_VCLK_CNTL`, `CG_ECLK_CNTL`, `CG_ACLK_CNTL`, `GCK_DFS_BYPASS_CNTL`, `CG_SPLL_FUNC_CNTL*`, `SPLL_CNTL_MODE`, spread-spectrum fields, and clock test/bypass controls.
- Lines 303-449: SMC indirect-address/data windows, message/response/mailbox argument registers, reset and clock-control fields, scratch/status, and firmware boot/readback fields.
- Lines 451-619: GPIO pad data, mask, enable, pinstrap, interrupt status/ack/enable/type/polarity, receiver, pull-up, and pull-down bitfields.
- Lines 621-789: SMU indirect windows, RCU event/control fields, chip configuration fuses, SMU miscellaneous fuses, SCLK VID fuses, GIO/IOC fuses, test efuse fields, ID straps, and fuse controller presence.
- Lines 791-817: SMU PLL operation frequency, SMU status, firmware load/progress fields, input-data start address, and efuse data.
- Lines 819-2593: `DPM_TABLE_1` through `DPM_TABLE_506`, modeling the SMU firmware DPM table as individual 32-bit register slots with packed fields.
- Lines 2595-2665: firmware flags, TDC status/current/VRM limit fields, feature enable/forced-status bits, and entity temperature.
- Lines 2667-3241: `MCARB_DRAM_TIMING_TABLE_1` through `_144`, covering memory arbitration DRAM timing entries and packed burst/padding fields.
- Lines 3241-3503: `MC_REGISTERS_TABLE_1` through `_113`, covering memory-controller register table metadata, addresses, and values.
- Lines 3505-3539: `FAN_TABLE_1` through `_9`, covering fan temperature thresholds, slopes, hysteresis, PWM/current values, refresh period, source, and maximum duty.
- Lines 3541-3625: `SOFT_REGISTERS_TABLE_1` through `_30`, covering SMU soft registers for reference clocks, timers, feature enables, display gaps/configuration, average activity, enabled-level bitmaps, log addresses, ULV counters, and reserved slots.
- Lines 3625-3763: `PM_FUSES_1` through `_19`, covering BAPM, VID, load-line, TDC, LPML, fuzzy fan, and leakage fuse fields.
- Lines 3763-4017: `SMU_PM_STATUS_0` through `_127`, each exposing a full 32-bit `DATA` field.
- Lines 4019-4095: thermal interrupt enable/control/status, thermal control/status, thermal interrupt threshold/mask fields, and multi-thermal status fields.
- Lines 4097-4135: fan duty-output and tachometer control/status fields.
- Lines 4137-4564: thermal monitor strap, TMON0/TMON1 RDIL/RDIR/interrupt/debug data fields. These repeat the same `Z`, `VALID`, and `TEMP` field layout across many sensor/result registers.
- Lines 4565-4584: beginning of `GENERAL_PWRMGT` fields, including global power management enable, static PM enable, thermal protection disable/type, SMIO index, ACPI low-voltage bits, voltage power management enable, spare bit 11, and GPU counter ACPI.

## Control Flow

There is no executable control flow in this chunk. Control flow is indirect: driver code includes this header and uses the macros to compose read/modify/write sequences against MMIO or SMU indirect registers.

Typical downstream patterns visible in the repository include:

- `WREG32_P(mmGENERAL_PWRMGT, value, mask)` in legacy DPM code for direct register updates.
- `RREG32_SMC(ixGENERAL_PWRMGT)` and `WREG32_SMC(ixGENERAL_PWRMGT, value)` for SMC indirect reads and writes.
- `PHM_WRITE_INDIRECT_FIELD(..., CGS_IND_REG__SMC, REGISTER, FIELD, value)` in PowerPlay SMU7/CI code, which depends on these `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` names.
- Thermal setup code writes temperature thresholds by shifting values with `CG_THERMAL_INT_CTRL__DIG_THERM_INTH__SHIFT`, `CG_THERMAL_INT_CTRL__DIG_THERM_INTL__SHIFT`, or `CG_THERMAL_CTRL__DIG_THERM_DPM__SHIFT` and masking with the matching field masks.

Because the header has no helpers of its own, all ordering, polling, locking, and error handling belongs to the caller and to the register access helpers.

## State Model

This file does not allocate or mutate software state. It describes hardware and SMU firmware state locations as constants:

- Clock and PLL state: divider, bypass, reset, power-on, mux, spread-spectrum, and test fields.
- SMC mailbox state: message, response, argument, indirect-index/data, scratch, firmware progress, and status fields.
- GPIO state: pad input/output/mask/enable, pinstraps, interrupt status, interrupt acknowledge, interrupt configuration, pull-up/down, and external trigger fields.
- Fuse/strap state: read-only or board/ASIC configuration such as disable bits, revision IDs, VID values, repair controls, and feature availability.
- DPM policy state: PID controller parameters, voltage tables, graphics/memory/link/UVD/VCE/ACP/SAMU levels, boot levels, intervals, temperature limits, SMIO table entries, BAPM coefficients, and boot voltage values.
- Firmware/feature state: interrupt flags, TDC status and limits, feature status flags, and entity temperature.
- Memory timing state: DRAM timing table and memory-controller table entries used by firmware or driver setup.
- Thermal/fan state: thresholds, interrupt masks/status, PWM/tachometer controls, thermal monitor readings, and strap/debug fields.
- Power-management state: the first part of `GENERAL_PWRMGT`, including global/static PM, thermal protection, low-voltage ACPI, and voltage PM controls.

Several groups represent packed firmware tables rather than ordinary standalone registers. The `DPM_TABLE_*`, `MCARB_DRAM_TIMING_TABLE_*`, `MC_REGISTERS_TABLE_*`, `FAN_TABLE_*`, and `SOFT_REGISTERS_TABLE_*` macros are meaningful only when paired with the corresponding SMU firmware memory/register map and the addresses in `smu_7_1_0_d.h`.

## Dependencies

Direct dependencies:

- C preprocessor support for `#define` and include guards.
- Consumers must include or otherwise know register addresses from `smu_7_1_0_d.h`; this mask header alone cannot address hardware.
- Consumers often depend on AMDGPU register helper macros such as `REG_GET_FIELD`, `REG_SET_FIELD`, `WREG32_P`, `RREG32_SMC`, `WREG32_SMC`, and PowerPlay `PHM_*_INDIRECT_FIELD` helpers. Those helpers construct the macro names from register and field tokens, so spelling is part of the API.

External semantic dependencies:

- SMU 7.1.0 hardware register layout.
- SMU firmware table ABI for DPM, soft registers, fan table, PM fuses, and status tables.
- ASIC family-specific access path selection: some registers use direct `mm*` addresses, while many use indirect `ix*` addresses via SMC access helpers.

## Risks

- Macro spelling is ABI-like inside the driver. Changing register or field token names can silently break token-pasting helpers such as `REG_GET_FIELD` and `PHM_WRITE_INDIRECT_FIELD`.
- Mask/shift mismatches would produce invalid hardware writes. This is high risk for clock/PLL, voltage, thermal, fuse, and power-management fields.
- Several field names contain `MASK` as part of the hardware field name, producing identifiers such as `CG_THERMAL_INT_CTRL__THERM_INTH_MASK_MASK`. This is intentional but easy to mishandle in tooling that strips suffixes naively.
- Full-width fields use `0xffffffff` with shift `0x0`; callers must avoid extra shifting or signed interpretation.
- Many table registers are generated as sequential numbered slots. Off-by-one mistakes in the companion address header or in table-structure assumptions would map values to the wrong firmware ABI field.
- The chunk boundary splits `GENERAL_PWRMGT`. A per-file summary must merge this chunk with the following chunk before treating `GENERAL_PWRMGT` coverage as complete.
- Reserved and spare fields are exposed as writable-looking masks. Callers should preserve reserved bits unless hardware documentation explicitly says they are safe to modify.
- Thermal fields encode temperatures in hardware-specific units and offsets; for example downstream code applies an offset before writing `CG_THERMAL_INT_CTRL` thresholds. The masks do not document units.

## Unresolved Cross-Chunk References

- `GENERAL_PWRMGT` continues after line 4584. Fields beginning with `GENERAL_PWRMGT__GPU_COUNTER_CLK_MASK` and later power-management bits are outside this chunk.
- The file continues after this chunk with additional power-management, frequency-transition voting, deep-sleep, LCAC, and ROM-related masks; those are needed for a complete per-file report.
- The matching register address definitions for every macro in this chunk are in `smu_7_1_0_d.h`, not here.
- Enumerated values for some bitfields may live in `smu_7_1_0_enum.h`; this chunk only provides bit positions and masks.
- Consumer behavior is distributed across legacy DPM, PowerPlay SMU7/CI, and AMDGPU ASIC code. This chunk does not define which fields are read-only, write-only, write-one-to-clear, or require sequencing delays.
