# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_1_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_1_sh_mask.h`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_1_sh_mask.h/chunk-df1fadd6d9e5-00001-of-00002_research.md` |
| 2 | 262144-285629 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_1_sh_mask.h/chunk-df1fadd6d9e5-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-df1fadd6d9e5-00001-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_1_sh_mask.h`

This chunk is a generated-style C header for AMD SMU 7.1.1 register bitfield documentation. It defines preprocessor constants only: each visible hardware register field has a `..._MASK` and matching `...__SHIFT` macro for extracting, setting, or composing bitfields in 32-bit MMIO/SMU register values. The file is protected by `SMU_7_1_1_SH_MASK_H` and carries an AMD MIT-style license notice.

Important symbol families include clock and PLL controls such as `CG_DCLK_CNTL`, `CG_VCLK_CNTL`, `CG_ECLK_CNTL`, `CG_ACLK_CNTL`, `CG_SPLL_FUNC_CNTL*`, `SPLL_CNTL_MODE`, `CG_SPLL_SPREAD_SPECTRUM*`, and clock pin controls. SMU indirect access is represented by `SMC_IND_INDEX*`, `SMC_IND_DATA*`, `SMU_IND_INDEX_*`, `SMU_IND_DATA_*`, and `SMC_IND_ACCESS_CNTL` auto-increment bits. Firmware and messaging interfaces appear through `SMC_MESSAGE_*`, `SMC_RESP_*`, `SMC_MSG_ARG_*`, `SMU_STATUS`, `SMU_FIRMWARE`, and `SMU_INPUT_DATA`.

A large part of the chunk maps firmware-visible tables: `MCARB_DRAM_TIMING_TABLE_*`, `MC_REGISTERS_TABLE_*`, `DPM_TABLE_*`, `SOFT_REGISTERS_TABLE_*`, `PM_FUSES_*`, and `SMU_PM_STATUS_*`. These encode memory timing, memory-controller register programming, dynamic power management policy, voltage levels, graphics/memory/link DPM levels, ACPI levels, soft registers, fuse-derived power data, and PM status slots. Thermal and fan controls are also visible via `CG_THERMAL_*`, `CG_MULT_THERMAL_*`, `CG_FDO_CTRL*`, `CG_TACH_*`, `THM_TMON0_*`, and power-management controls like `GENERAL_PWRMGT`, `SCLK_PWRMGT_CNTL`, `SCLK_DEEP_SLEEP_CNTL*`, and `LCLK_DEEP_SLEEP_CNTL*`.

There are no functions, structs, includes, or executable logic in the visible chunk. Its dependencies are implicit: consumers must already know the corresponding register addresses from companion register-offset headers and must use these masks/shifts with the driver’s MMIO or SMU indirect access helpers. Integration-wise, this header is ABI/binary-tooling relevant because the numeric constants define exact hardware bit layouts; changing a mask or shift changes how the kernel programs clocks, power states, thermal thresholds, firmware tables, GPIOs, fuses, and status registers.

Risks are mostly correctness and maintainability risks. Many fields are full-width `0xffffffff`, making them easy to treat as scalar table words rather than packed fields. Several names include repeated `MASK_MASK` patterns, for example `SCLK_DEEP_SLEEP_CNTL__SMU_BUSY_MASK_MASK`, which likely reflect hardware field names and should not be “cleaned up” casually. The chunk ends mid-definition at `PWR_DISP_TIMER_5_CONTROL__`, so this is only a partial view of the file and later macros or the closing include guard are not visible. Edits should be generated from authoritative register specs, not hand-adjusted, because off-by-one shifts or stale table indices would create silent hardware programming bugs.

Study notes: read macro names as `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT`. Typical usage is `(value & FIELD_MASK) >> FIELD_SHIFT` for reads, and `(field_value << FIELD_SHIFT) & FIELD_MASK` for writes. The repeated indexed groups are useful for understanding firmware table layout: `GraphicsLevel_0..7`, `MemoryLevel_0..3`, `LinkLevel_0..7`, voltage-level arrays, SMIO entries, PM status slots, and thermal sensor data all appear as flattened register/table words.

### Chunk 2: `chunk-df1fadd6d9e5-00002-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_1_sh_mask.h`

Partial hardware register bitfield header for AMD SMU 7.1.1. This chunk is entirely preprocessor definitions mapping register fields to masks and shifts; there is no executable logic, type definition, or inline helper code visible.

Purpose: provide symbolic constants for extracting or composing bitfields in SMU-related MMIO/register values. The visible regions cover display timer interrupt controls, VDDGFX idle control, LCAC monitor controls, ROM/SMC indirect access, ROM software command/data registers, and current power-gating status bits.

Important symbols/configuration:
- `PWR_DISP_TIMER_5_CONTROL` through `PWR_DISP_TIMER_15_CONTROL`: repeated fields for display timer interrupt count, enable, running status, mask, interrupt status, acknowledge/status, and interrupt bit.
- `PWR_DISP_TIMER_CONTROL2__DISP_TIMER_PULSE_WIDTH_*`: pulse width field.
- `VDDGFX_IDLE_PARAMETER_*`, `VDDGFX_IDLE_CONTROL_*`, `VDDGFX_IDLE_EXIT_*`: graphics-voltage idle detection/control fields.
- `LCAC_MC0_CNTL` through `LCAC_MC3_CNTL`, plus `LCAC_CPL_CNTL`: enable, threshold, block ID, and signal ID fields; each has corresponding full-width override select/value registers.
- `ROM_SMC_IND_INDEX` / `ROM_SMC_IND_DATA`: full-width indirect SMC address/data fields.
- `ROM_CNTL`, `ROM_STATUS`, `CGTT_ROM_CLK_CTRL0`, `ROM_INDEX`, `ROM_DATA`, `ROM_START`: ROM access and clock/control/status fields.
- `ROM_SW_CNTL`, `ROM_SW_STATUS`, `ROM_SW_COMMAND`, `ROM_SW_DATA_1` through `ROM_SW_DATA_64`: software ROM command path and data payload fields.
- `CURRENT_PG_STATUS__VCE_PG_STATUS_MASK` and `CURRENT_PG_STATUS__UVD_PG_STATUS_MASK`: visible power-gating status masks.
- The file closes with `#endif /* SMU_7_1_1_SH_MASK_H */`, so this is the tail of a guarded header.

Dependencies and integration role: this header depends only on the C preprocessor. It is intended to be included by AMDGPU/SMU driver code that reads or writes ASIC registers, usually alongside a companion register-address header. Consumers are expected to combine these `*_MASK` and `*__SHIFT` macros with register values.

Risks:
- These constants are ABI/hardware-contract sensitive; an incorrect mask or shift can silently program the wrong hardware bit.
- Many repeated timer and ROM data definitions are mechanically patterned, so copy/paste or generator errors are plausible and hard to catch by normal compilation.
- The macro name `PWR_DISP_TIMER_*__DISP_TIMER_INT_MASK_MASK` is awkward but intentional: the field name appears to be `DISP_TIMER_INT_MASK`, and the suffix adds `_MASK`.
- The first visible line is truncated relative to normal macro style: `DISP_TIMER_INT_ENABLE_MASK 0x2000000`, so this chunk cannot confirm the complete macro name at the boundary.

Study notes:
- Treat this as generated or vendor-derived register metadata, not hand-written logic.
- When studying callers, look for patterns like `(value & FIELD_MASK) >> FIELD__SHIFT` or writes that shift field values before masking.
- The display timer blocks share identical layouts across timers 5-15.
- The ROM software data registers are full 32-bit payload slots, while command/control registers pack instruction, address, sizes, and status bits.
