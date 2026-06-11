## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`

This chunk is a hardware register bitfield header for AMD DPCS 4.2.2 display/PHY control blocks. It defines C preprocessor macros for register field shifts and masks, mostly 16-bit fields, under names like `DPCSSYS_CR0_RAWLANE{0,1,2}_DIG_*__FIELD__SHIFT` and `...__FIELD_MASK`.

Important visible areas:

- Raw lane digital PCS/PMA control for lanes 0, 1, and 2.
- TX/RX PCS override and status fields:
  - `PCS_XF_TX_OVRD_IN`, `TX_OVRD_IN_1`, `TX_OVRD_IN_2`
  - `PCS_XF_RX_OVRD_IN`, `RX_OVRD_IN_1..3`, `RX_OVRD_OUT`, `RX_OVRD_OUT_1/2`
  - `TX_PCS_IN/OUT`, `RX_PCS_IN/OUT`
- PMA interface override fields:
  - `PMA_XF_LANE_OVRD_IN/OUT`
  - `PMA_XF_SUP_OVRD_IN`, `SUP_PMA_IN`
  - `PMA_XF_TX_OVRD_OUT`, `RX_OVRD_OUT`
  - MPHY/PWM and adaptation override registers
- FSM control/status:
  - `FSM_FSM_OVRD_CTL`, `FSM_MEM_ADDR_MON`, `FSM_STATUS_MON`
  - many `FSM_FAST_*` flags for RX/TX calibration and adaptation paths
  - `FSM_CR_LOCK`, `FSM_TX_DCC_FLAGS`, `FSM_TX_DCC_STATUS`
- IRQ status, clear, and mask fields:
  - RX reset/request/rate/pstate/adapt/phase-cal events
  - TX reset/request events
  - lane loopback and DCC on-demand events
  - paired `*_IRQ`, `*_IRQ_CLR`, and `IRQ_MASK` macros

The macro convention is consistent: `__SHIFT` gives the starting bit and `MASK` gives the already-positioned mask. Consumers are expected to combine these with register read/modify/write helpers elsewhere, using the mask to preserve unrelated bits and the shift to encode/decode field values.

There are no functions, types, includes, or executable logic visible in this chunk. Dependencies are implicit: this header is useful only with companion register address definitions and AMD DRM register access helpers that know which MMIO register each macro names.

Integration role: this is ABI/binary-tooling-relevant hardware interface data. Driver code can use these constants to program DisplayPort/PHY lane state, power/reset handshakes, calibration FSM behavior, test overrides, loopback controls, clock/data enables, and interrupt masking/clearing for specific raw lanes.

Risks and study notes:

- The file is likely generated or derived from hardware specs; manual edits are high risk.
- Lane blocks are highly repetitive but not perfectly interchangeable; do not assume lane 0, 1, and 2 fields are identical without checking each macro.
- Many fields are override enables paired with override values. Setting a value bit without its corresponding enable bit likely has no effect; setting enable bits accidentally can bypass normal PCS/PMA/FSM control.
- Reserved masks are explicitly present. Code should avoid writing arbitrary values into reserved fields.
- The chunk starts and ends mid-definition, so the first and last visible lines are incomplete partial context and should not be treated as standalone valid declarations.
