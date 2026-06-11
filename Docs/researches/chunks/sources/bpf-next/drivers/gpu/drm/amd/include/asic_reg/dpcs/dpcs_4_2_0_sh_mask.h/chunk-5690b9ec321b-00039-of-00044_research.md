## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`

This chunk is a generated AMD GPU ASIC register bitfield header for DPCS 4.2.0. It defines C preprocessor constants for register field shifts and masks, using the pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. The visible portion is entirely macro data, not executable logic.

Purpose and role: these macros let AMD DRM driver code pack, unpack, and update hardware register fields without hard-coded bit numbers. The visible registers cover DPCS CR4 lane 3, raw common, raw lane 0, and the beginning of raw lane 1 register fields. Most fields are 16-bit register layouts, with masks such as `0x0000FFFFL`, reserved upper-bit masks, and one-bit control/status fields.

Important symbol groups:
- `DPCSSYS_CR4_LANE3_DIG_ASIC_*`: lane 3 ASIC-facing TX/RX input, output, override, loopback, power-state, and analog override/status fields.
- `DPCSSYS_CR4_LANE3_DIG_TX_PWRCTL_*`: TX power control states `P0`, `P0S`, `P1`, `P2`, power-up timing, DCC bank/DAC controls, and clock alignment.
- `DPCSSYS_CR4_LANE3_DIG_RX_STAT_*`: RX statistic/match/counter controls, pattern masks, sample counters, and status-counter enable fields.
- `DPCSSYS_CR4_RAWCMN_DIG_*`: common PHY/MPLL control, MPLLA/MPLLB override and spread-spectrum controls, SRAM init/boot-load controls, power-gating overrides, firmware/id-code fields, rtune values, and common calibration/status fields.
- `DPCSSYS_CR4_RAWLANE0_DIG_*`: raw lane 0 PCS/PMA TX/RX override paths, ATE override paths, FSM controls/status/fast calibration flags, IRQ status/clear/mask fields, OCLA debug enables, and lane TX/RX control registers.
- `DPCSSYS_CR4_RAWLANE1_DIG_PCS_XF_TX_*`: visible start of lane 1 TX override definitions, mirroring lane 0 style before the chunk cuts off.

Dependencies are implicit: this header depends only on the C preprocessor and consumers that know the matching register addresses, likely from a paired offset/header file. It does not include types, functions, structs, or other headers in this chunk.

Integration role: driver code can combine these masks and shifts with register read/modify/write helpers. For example, a caller would clear a field with `~FIELD_MASK`, shift a value by `FIELD__SHIFT`, mask it, then write the register. The naming encodes the register block, lane, register, and field, making it suitable for generated register access tables and low-level display PHY programming.

Risks:
- This is ABI/hardware-contract data: incorrect masks or shifts can misprogram PHY, clock, power, calibration, interrupt, or loopback behavior.
- Many fields are override-enable/value pairs; setting an override value without its enable bit, or leaving an override enabled unintentionally, could create subtle bring-up or link-training failures.
- Reserved masks are present and should not be written casually; callers should preserve reserved bits unless hardware documentation says otherwise.
- The chunk starts mid-definition and ends mid-definition, so file-level guards, includes, and the complete lane 1 definitions are not visible here.

Study notes:
- Read each register block as a 16-bit layout: masks usually line up with contiguous fields and `RESERVED_*` fills the remainder.
- Pay special attention to repeated lane patterns. Lane 0 and lane 1 appear mechanically duplicated, so discrepancies may indicate either hardware differences or generation errors.
- TX/RX control paths are split between PCS-facing, PMA-facing, ASIC-facing, ATE, and analog override namespaces; the prefix tells which interface boundary the field belongs to.
- For debugging, IRQ groups include separate status, clear, and mask registers, so consumers must use the matching macro family rather than assuming write-one-to-clear behavior from the name alone.
