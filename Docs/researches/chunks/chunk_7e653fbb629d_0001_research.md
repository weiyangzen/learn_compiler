# Chunk Research: chunk_7e653fbb629d_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_1_sh_mask.h`
Line range: 1-4455

## Scope

This chunk is the opening and majority slice of the generated SMU 7.1.1 register shift/mask header. It starts with the AMD MIT-style license, opens the `SMU_7_1_1_SH_MASK_H` include guard, and defines C preprocessor constants for bit masks and bit shifts used to pack and unpack fields in SMU, clock, power-management, thermal, ROM, fuse, GPIO, and firmware table registers.

The range is data-only preprocessor content. It contains no functions, structs, enums, executable statements, or local storage. Within lines 1-4455 there are 4,430 `#define` lines, including 2,215 `*_MASK` definitions and 2,214 `*__SHIFT` definitions. The one-count mismatch is caused by the chunk ending at `PWR_DISP_TIMER_5_CONTROL__DISP_TIMER_INT_ENABLE_MASK`; its matching shift macro is on the next line outside this requested range.

## APIs And Data Defined

- The public API surface is a large set of macros named `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT`.
- Mask macros hold raw register bit masks, such as `CG_DCLK_CNTL__DCLK_DIVIDER_MASK 0x7f`, `SMC_IND_ACCESS_CNTL__AUTO_INCREMENT_IND_0_MASK 0x1`, `FEATURE_STATUS__SCLK_DPM_ON_MASK 0x1`, and `PWR_DISP_TIMER_5_CONTROL__DISP_TIMER_INT_ENABLE_MASK 0x2000000`.
- Shift macros hold the corresponding right-shift amount for the field, such as `CG_DCLK_CNTL__DCLK_DIVIDER__SHIFT 0x0`, `CG_SPLL_FUNC_CNTL__SPLL_REF_DIV__SHIFT 0x5`, and `FEATURE_STATUS__VOLTAGE_CONTROLLER_ON__SHIFT 0xd`.
- Many whole-register fields use mask `0xffffffff` and shift `0x0`; these represent table entries, data ports, status data words, message arguments, SRAM/firmware words, or indirect data registers.

Major visible register families include:

- SMU indirect access and messaging: `GCK_SMC_IND_*`, `SMC_IND_*`, `SMU_IND_*`, `SMU_SMC_IND_*`, `SMC_MESSAGE_*`, `SMC_RESP_*`, `SMC_MSG_ARG_*`, `SMC_SYSCON_*`, `SMU_FIRMWARE`, `SMU_STATUS`, `SMU_INPUT_DATA`, and `SMU_PM_STATUS_0` through `SMU_PM_STATUS_127`.
- Clock and PLL controls: `CG_DCLK_CNTL`, `CG_VCLK_CNTL`, `CG_ECLK_CNTL`, `CG_ACLK_CNTL`, `GCK_DFS_BYPASS_CNTL`, `CG_SPLL_FUNC_CNTL*`, `SPLL_CNTL_MODE`, `CG_SPLL_SPREAD_SPECTRUM*`, `MPLL_BYPASSCLK_SEL`, clock-pin controls, PLL test controls, ADFS bypass controls, ACPI/deep-sleep dividers, and frequency-transition voting registers.
- GPIO and pad interrupt controls: `GPIOPAD_SW_INT_STAT`, `GPIOPAD_STRENGTH`, `GPIOPAD_MASK`, `GPIOPAD_A`, `GPIOPAD_EN`, `GPIOPAD_Y`, `GPIOPAD_PINSTRAPS`, GPIO interrupt status/ack/enable/type/polarity, external trigger control, receiver select, and pull-up/pull-down enables.
- Reset, fuse, strap, and harvest state: `RCU_UC_EVENTS`, `RCU_MISC_CTRL`, `CC_RCU_FUSES`, `CC_SMU_MISC_FUSES`, `CC_SCLK_VID_FUSES`, `CC_GIO_*_FUSES`, `CC_SMU_TST_EFUSE1_MISC`, `CC_TST_ID_STRAPS`, `CC_FCTRL_FUSES`, `CC_HARVEST_FUSES`, and `PM_FUSES_*`.
- Firmware-visible tables: `MCARB_DRAM_TIMING_TABLE_*`, `MC_REGISTERS_TABLE_*`, the large `DPM_TABLE_*` range, and `SOFT_REGISTERS_TABLE_*`. These expose packed fields for DRAM timing, register/value tables, PID controller parameters, voltage levels, graphics/memory/link DPM levels, ACPI levels, SMIO entries, thermal/power thresholds, BAPM coefficients, boot voltages, and firmware counters.
- Runtime power/thermal controls: `FIRMWARE_FLAGS`, `TDC_STATUS`, `TDC_MV_AVERAGE`, `TDC_VRM_LIMIT`, `FEATURE_STATUS`, `ENTITY_TEMPERATURES_1`, `CG_THERMAL_*`, `CG_MULT_THERMAL_*`, `CG_FDO_CTRL*`, `CG_TACH_*`, `CC_THM_STRAPS0`, `THM_TMON0_*`, `GENERAL_PWRMGT`, `CNB_PWRMGT_CNTL`, `SCLK_PWRMGT_CNTL`, target/current profile indexes, ULV and VDDGFX idle controls, and display timer controls.

## Control Flow

There is no runtime control flow in this chunk. These macros affect control flow indirectly through C code that uses field helpers to read, modify, and write hardware registers.

Typical consuming flow:

1. A VI/Iceland source file includes `smu_7_1_1_d.h` for register addresses and this header for field masks and shifts.
2. A field helper, such as `PHM_SET_FIELD`, `PHM_WRITE_FIELD`, `PHM_READ_INDIRECT_FIELD`, or driver-local bit manipulation, pastes a register name and field name into `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT`.
3. The helper clears, inserts, extracts, or tests a field in a 32-bit MMIO or SMC-indirect register value.
4. The resulting value is written to a register, stored into an SMU firmware table, or used to choose the next power-management action.

Examples visible in consumers include UVD clock programming in `amdgpu/vi.c`, which clears and sets `CG_DCLK_CNTL`/`CG_ECLK_CNTL` divider fields, and `iceland_smumgr.c`, which programs SPLL fields, SMC indirect auto-increment, thermal/fan fields, DPM tables, and `FEATURE_STATUS`.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- The constants are compile-time data used to encode and decode 32-bit hardware register values and SMU firmware table words.
- Consumers can affect clock state for DCLK/VCLK/ECLK/ACLK/SCLK/LCLK, SPLL configuration, spread spectrum, bypass routing, ACPI/deep-sleep behavior, frequency-transition votes, GPIO interrupt state, firmware boot/loading state, SMC message arguments/responses, DPM tables, memory timing tables, voltage levels, thermal thresholds, fan PWM/tachometer settings, display timers, and power-gating or idle controls.
- The DPM and soft-register table masks define the binary contract between the host driver and SMU firmware. A wrong mask or shift can corrupt one table field while leaving adjacent packed fields intact enough to make the failure non-obvious.
- Repeated status/data banks such as `SMU_PM_STATUS_*`, `ROM_SW_DATA_*` outside this range, and `SMC_MESSAGE_*`/`SMC_RESP_*` are intentionally uniform 32-bit words; their numbering is part of the ABI expected by firmware and register-access helpers.

## Dependencies

- Direct local includes of this SMU 7.1.1 mask header are in `sources/linux/drivers/gpu/drm/amd/amdgpu/vi.c` and `sources/linux/drivers/gpu/drm/amd/pm/powerplay/smumgr/iceland_smumgr.c`.
- The matching register-address header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_1_d.h`; it supplies `mm*` and `ix*` register constants used with these masks and shifts.
- The matching enum/value header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_1_enum.h`; it supplies named field values where generated enumerations exist.
- Consumers rely on AMDGPU and PowerPlay access helpers, including `RREG32_SMC`, `WREG32_SMC`, `cgs_read_register`, `cgs_write_register`, `cgs_read_ind_register`, `cgs_write_ind_register`, `PHM_SET_FIELD`, `PHM_WRITE_FIELD`, `PHM_WRITE_INDIRECT_FIELD`, and `PHM_READ_INDIRECT_FIELD`.
- Neighbor generated SMU headers such as `smu_7_1_0_sh_mask.h`, `smu_7_1_2_sh_mask.h`, and `smu_7_1_3_sh_mask.h` define related ASIC variants. Some field names and bit positions match, but SMU 7.1.1 should be treated as its own hardware/firmware contract.

## Risks And Invariants

- Numeric masks and shifts must match the ASIC register specification exactly. A one-bit error can program the wrong clock divider, power state, thermal threshold, voltage field, interrupt bit, or firmware-table member.
- Macro names are API, not decoration. Token-pasting helpers depend on the exact `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT` spelling.
- Mask/shift pairs are expected for nearly every field. This chunk ends halfway through `PWR_DISP_TIMER_5_CONTROL__DISP_TIMER_INT_ENABLE`, so range-local validation must allow that pair to continue outside the chunk.
- The generated names include fields ending in `MASK`, producing symbols like `CG_THERMAL_INT_CTRL__THERM_INTH_MASK_MASK` and `SCLK_DEEP_SLEEP_CNTL__SMU_BUSY_MASK_MASK`. These doubled `MASK` names are intentional generated identifiers and should not be normalized manually.
- Many tables use dense numeric suffixes. Reordering, renumbering, or deleting an apparently reserved `DPM_TABLE_*`, `MC_REGISTERS_TABLE_*`, `PM_FUSES_*`, or `SMU_PM_STATUS_*` macro can break firmware-facing layout assumptions.
- Full-word `0xffffffff` fields are not redundant; they define table or data-port words that helpers may still address by generated field name.
- This range opens the include guard but does not close it. The closing `#endif` is outside the requested chunk at the end of the full file.

## Unresolved Cross-Chunk References

- Lines after 4455 contain the rest of `PWR_DISP_TIMER_5_CONTROL`, display timers 6-15, `PWR_DISP_TIMER_CONTROL2`, VDDGFX idle controls, LCAC monitor controls, ROM indirect/control/status/index/data/software-transfer fields, power-gating status fields, and the closing include guard.
- The exact register addresses for all fields are outside this chunk in `smu_7_1_1_d.h`.
- Named enumerated values for some fields are outside this chunk in `smu_7_1_1_enum.h`.
- The firmware structures corresponding to `DPM_TABLE_*`, `SOFT_REGISTERS_TABLE_*`, `MCARB_DRAM_TIMING_TABLE_*`, and `MC_REGISTERS_TABLE_*` are not defined here; this chunk only exposes their packed bit layouts.
- Runtime sequencing rules for safe clock, PLL, thermal, voltage, and firmware-table updates live in consumers such as `vi.c`, `iceland_smumgr.c`, and broader PowerPlay/SMU code, not in this generated header.
