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
