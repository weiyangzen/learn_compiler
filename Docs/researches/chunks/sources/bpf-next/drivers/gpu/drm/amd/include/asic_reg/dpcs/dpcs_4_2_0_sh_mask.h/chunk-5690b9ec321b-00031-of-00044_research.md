## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`

This chunk is a generated-style AMD DPCS 4.2.0 register bitfield header. It defines `#define` constants for register field shifts and masks, mostly for 16-bit PHY/DPCS control/status registers under `DPCSSYS_CR3_*`. The visible portion starts mid-file and does not include include guards or address definitions.

Important symbol patterns:

- Each register block is introduced by a comment like `//DPCSSYS_CR3_RAWLANE0_DIG_PCS_XF_TX_OVRD_IN`.
- Fields are represented as paired macros:
  - `...__FIELD__SHIFT`
  - `...__FIELD_MASK`
- Masks use `L`-suffixed hex literals, commonly constrained to `0x0000FFFFL`.
- Register groups visible here include:
  - Lane 3 analog TX/DCC/ATB/termination/status controls: `DPCSSYS_CR3_LANE3_*`
  - Raw common PLL, SSC, reset, SRAM, RTUNE, power-gating, and firmware ID fields: `DPCSSYS_CR3_RAWCMN_*`
  - Raw lane 0 and lane 1 PCS/PMA/FSM/IRQ/TX/RX controls: `DPCSSYS_CR3_RAWLANE0_*`, `DPCSSYS_CR3_RAWLANE1_*`

Dependencies are implicit: this header provides constants consumed by AMDGPU DRM display/PHY code when composing MMIO register values. It has no functions, types, or includes in the visible chunk. It depends on external code knowing the corresponding register addresses and using these field macros with read/modify/write helpers.

Integration role: this file is ABI/binary-tooling relevant because it encodes hardware register layout. Callers likely use these masks and shifts to program DisplayPort/PHY lane behavior, PLL selection, RX/TX state machines, calibration, loopback, IRQ masks/clears, and analog overrides. The repeated lane blocks indicate a per-lane register map where lane 0 and lane 1 have nearly identical layouts.

Notable visible controls:

- PLL/common: `MPLLA_*`, `MPLLB_*`, SSC range/clock/enable overrides, bandwidth override values, fractional control overrides.
- Power/reset: `PHY_FUNC_RST`, `PMA_PWR_STABLE_OVRD`, `PCS_PWR_STABLE_OVRD`, `PG_RESET_OVRD_*`, `PG_MODE_EN_OVRD_*`.
- Lane TX/RX PCS: `PSTATE`, `RATE`, `WIDTH`, `LPD`, `MPLL_EN`, `MPLLB_SEL`, `RESET`, `REQ`, `ACK`, `DETRX_REQ`, `DETRX_RESULT`.
- RX adaptation/equalization: `ADAPT_AFE_EN`, `ADAPT_DFE_EN`, `ADAPT_REQ`, `ADAPT_CONT`, `OFFCAN_CONT`, `RX_ADAPT_FOM`, `EQ_ATT_LVL`, `EQ_VGA*_GAIN`, `EQ_CTLE_*`, `EQ_DFE_TAP1`.
- FSM/debug: `FSM_JMP_ADDR`, `FSM_OVRD_EN`, `FSM_BREAK`, `FSM_STATUS_MON`, many `FAST_RX_*` and `FAST_TX_*` calibration flags.
- IRQ handling: per-event IRQ status and clear fields plus `IRQ_MASK` / `IRQ_MASK_2`.

Risks:

- Any incorrect shift/mask value can corrupt adjacent hardware fields; many registers pack unrelated control bits into the same 16-bit word.
- Reserved masks are defined but should generally not be written as active values unless the hardware programming guide requires it.
- Lane blocks are highly repetitive; copy/paste or generated mismatches between lane 0 and lane 1 would be easy to miss.
- Several fields are override-enable/value pairs. Setting a value without its corresponding override enable, or leaving override enables set, can cause confusing PHY behavior.
- The chunk ends mid-definition at `DPCSSYS_CR3_RAWLANE1_DIG_IRQ_CTL_RX_PSTATE_IRQ_CLR`, so this is not enough to validate the complete lane 1 IRQ section.

Study notes:

- Treat this as register metadata, not executable logic.
- Learn the naming hierarchy first: `CR3` block, `RAWCMN` common registers, `RAWLANE<N>` per-lane registers, then submodules like `PCS_XF`, `PMA_XF`, `FSM`, `IRQ_CTL`, `TX_CTL`, `RX_CTL`.
- When reading call sites, search for the base register name without `__SHIFT`/`_MASK` to see how fields are combined.
- For bitfield writes, verify both mask and shift are used consistently, especially for multi-bit fields like `RATE`, `WIDTH`, `IBOOST_LVL`, `VCO_LD_VAL`, `REF_LD_VAL`, and equalization controls.
