## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

This chunk is a generated-style AMD DCN 3.2 register bitfield header. It defines `#define` constants for register field shifts and masks, mostly for C20 PHY CR4 lane 3 RX/FSM blocks and always-on lane AON0/AON1 TX/RX calibration/control blocks. The definitions are ABI/hardware-interface relevant: driver code can compose, extract, and update MMIO/register values using stable symbolic names rather than literal bit positions.

Important symbol patterns:

- Every visible register field has paired `__SHIFT` and `__MASK` macros, for example `...__RX_REQ_IRQ_MSK__SHIFT` and `...__RX_REQ_IRQ_MSK_MASK`.
- Masks are 16-bit-oriented values with `L` suffix, commonly `0x0001L`, `0x00FFL`, `0xFFFFL`, and reserved-field masks such as `0xFFF0L`.
- Major visible register groups include:
  - `C20_PHY_CR4_RAWLANE3_DIG_RX_FW_XF_*`: firmware/RX crossfire handshake, override, clock, adaptation, FOM, TX pre/main/post direction fields.
  - `C20_PHY_CR4_RAWLANE3_DIG_RX_IRQ_CTL_*`: RX IRQ masks, enables, status bits, and clear bits for reset, request, rate, pstate, adapt, term control, and margining events.
  - `C20_PHY_CR4_RAWLANE3_DIG_RX_CTL_*`: RX termination, adaptation status/mode, PPM drift, CDR detector status, PMA misc control, IQ/phase/margin controls.
  - `C20_PHY_CR4_RAWLANE3_DIG_FSM_*`: firmware state-machine override, jump bank, breakpoints, status monitor, scratch registers, lock bits, fast/skip calibration flags.
  - `C20_PHY_CR4_RAWLANEAON0_DIG_*` and start of `...AON1...`: always-on lane calibration/control fields for TX/RX DCC, SRAM recovery, startup/continuous algorithm skip controls, fast flags, VDAC/IDAC offsets, adaptation banks, and signal-detect controls.

Dependencies are implicit preprocessor dependencies only. This chunk contains no includes, functions, structs, or executable code. It is intended to be included by AMDGPU/DCN register access code that knows the corresponding register addresses from other generated headers and applies these masks/shifts through register read/modify/write helpers.

Integration role: this file is part of the hardware register contract for DCN 3.2 display/PHY programming. Higher-level driver code can use these constants for lane bring-up, calibration bypass/skip control, interrupt masking/clearing, adaptation monitoring, signal-detect configuration, DCC calibration, and firmware FSM diagnostics.

Risks and cautions:

- These constants must exactly match the ASIC register specification. A wrong mask or shift can silently program the wrong hardware bit.
- Many fields are `RESERVED_*`; driver code should generally preserve reserved bits during read/modify/write unless the hardware spec says otherwise.
- The chunk starts mid-definition and ends mid-symbol, so file-level guards, includes, address definitions, and adjacent fields are not visible here.
- Repetitive generated naming across AON0/AON1 and bank 0-3 makes copy/paste errors easy; automated generation or diffing against vendor register specs is important.

Study notes: read names by hierarchy: `C20_PHY_CR4` identifies the PHY block, `RAWLANE3` or `RAWLANEAON0/1` identifies lane/always-on lane scope, `DIG_RX`, `DIG_TX`, or `DIG_FSM` identifies the sub-block, and the final components identify the register and field. The visible masks show most registers are 16-bit packed control/status words, often with paired full-rate/half-rate or banked calibration values.
