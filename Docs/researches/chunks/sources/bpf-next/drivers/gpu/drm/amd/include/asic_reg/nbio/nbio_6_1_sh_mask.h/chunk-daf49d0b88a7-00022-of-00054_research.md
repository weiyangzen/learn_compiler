## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield header for NBIO 6.1, specifically a Synopsys/DWC PCIe PHY block namespace like `DWC_E12MP_PHY_X4_NS_X4_0_*`. It defines C preprocessor constants for register field shifts and masks, not executable logic.

Important symbols are consistently named as:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

The visible registers cover common PHY PLL controls and per-lane digital PCS/PMA/AON/FSM/IRQ controls. Early definitions configure common MPLL-B spread-spectrum and bandwidth overrides, such as `RAWCMN_DIG_MPLLB_BW_OVRD_IN`, `RAWCMN_DIG_MPLLB_SSC_CTL_OVRD_IN`, and `RAWCMN_DIG_MPLLB_SSC_EN_OVRD_IN`. Most fields are 16-bit masks with `L` suffix constants, often reserving unused upper bits.

The main visible pattern is repeated lane-local definitions for `RAWLANE0`, `RAWLANE1`, `RAWLANE2`, and the start of `RAWLANE3`. Each lane exposes equivalent TX/RX PCS override/input/output fields, adaptation controls, FSM status/control, AON calibration and tuning status, IRQ bits, PMA override handshakes, and RX/TX control timing. Examples include `PCS_XF_TX_OVRD_IN`, `PCS_XF_RX_OVRD_IN_3`, `FSM_STATUS_MON`, `AON_FAST_FLAGS`, `IRQ_CTL_IRQ_MASK`, `PMA_XF_LANE_OVRD_IN`, and `RX_CTL_RX_LOS_MASK_CTL`.

Dependencies are purely compile-time: downstream AMDGPU kernel C code can include this header and use these masks/shifts with MMIO register read/modify/write helpers. The chunk itself includes no types, functions, includes, or guards in view. Integration depends on matching address definitions elsewhere; this file supplies field layout only.

Risks are hardware-layout sensitivity and copy/generated repetition. A wrong mask or shift can silently program the wrong PHY bit, especially where override-enable fields sit beside override values. Reserved masks are present but should generally not be written as active data unless caller code intentionally preserves or clears them according to hardware guidance. Lane repetition also makes accidental cross-lane macro use easy because only the lane number differs.

Study notes: treat this as ABI-like hardware contract data. Verify field width from mask before shifting values into registers, preserve reserved bits during read/modify/write, and compare lane macros carefully when auditing PHY bring-up, reset, adaptation, interrupt masking, or PLL override code.
