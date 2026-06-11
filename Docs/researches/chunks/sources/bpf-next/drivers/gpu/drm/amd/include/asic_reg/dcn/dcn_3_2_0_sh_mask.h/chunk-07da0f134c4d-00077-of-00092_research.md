## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

This chunk is a generated-style AMD DCN 3.2.0 ASIC register field header. It defines `#define` constants for bit shifts and masks used to read/write C20 PHY lane registers, mostly 16-bit register fields with `0x....L` masks. The visible region covers CR3 lane analog RX controls, raw lane TX/RX PCS/FW/PMA cross-interface registers, IRQ controls, FSM/debug controls, and always-on TX calibration/status registers.

Important symbol pattern:

- Each register block is introduced by a comment such as `//C20_PHY_CR3_RAWLANEX_DIG_RX_PCS_XF_CNTX_CFG_0`.
- Field shift macros use `REGISTER__FIELD__SHIFT`.
- Field mask macros use `REGISTER__FIELD_MASK`.
- Most masks are 16-bit, with explicit `RESERVED_*` fields documenting unused bit ranges.
- Many registers follow override/value pairs, for example `*_OVRD_VAL` plus `*_OVRD_EN`, indicating software-forced hardware signals.
- Interrupt blocks provide mask, enable, status, and clear fields for TX/RX events.

Major visible register groups:

- `C20_PHY_CR3_LANEX_DIG_ANA_XF_RX_*`: RX analog calibration and control fields, including DAC calibration, AFE trim, AFE override inputs, scope, slicer control, IQC bypass/data override, loopback, termination, and RX analog status registers.
- `C20_PHY_CR3_RAWLANEX_DIG_TX_PCS_XF_*`: TX PCS cross-interface controls for reset/request handshakes, power state, low-power detect, data enable, invert, clock readiness, beacon, MPLL selection, lane deskew, recalibration, context selection, and context configuration.
- `C20_PHY_CR3_RAWLANEX_DIG_TX_FW_XF_*`: TX firmware interface controls with reset/request, rate, MPLL, lane number, clock/deskew, and ACK status.
- `C20_PHY_CR3_RAWLANEX_DIG_TX_IRQ_CTL_*`: TX interrupt mask/enable/status/clear definitions for rate, request, reset, loopback enable/disable, RTUNE, termination control, and lane transceiver mode.
- `C20_PHY_CR3_RAWLANEX_DIG_RX_PCS_XF_*`: RX PCS cross-interface controls for reset/request, pstate, data enable, invert, CDR SSC, adaptation, margining IQ/VDAC, recalibration, loopback, context selection, and RX equalization context config.
- `C20_PHY_CR3_RAWLANEX_DIG_RX_FW_XF_*`: RX firmware interface fields for rate/width/DFE bypass overrides, adaptation request, `DELTA_IQ`, ACK/RX-valid override, adaptation FOM, TX pre/main/post direction hints, and RX clock enable/reset controls.
- `C20_PHY_CR3_RAWLANEX_DIG_RX_IRQ_CTL_*`: RX interrupt mask/enable/status/clear definitions for request, rate, pstate, adaptation, reset, termination, and margining lifecycle events.
- `C20_PHY_CR3_RAWLANEX_DIG_RX_CTL_*`: RX control/status fields for termination code, continuous adaptation/offcan status, adapt mode/selection, PPM drift, CDR detect state, PMA misc controls, adaptation FOM/error/IQ values, phase adjustment, margin deltas/status/errors, FSM IRQ enables, and IQ code read/write.
- `C20_PHY_CR3_RAWLANEX_DIG_FSM_*`: PHY FSM override/debug controls, jump address/bank, breakpoints, memory address monitor, status monitor, firmware config stage, scratch registers, CR locks, fast-path flags, and many skip/fast calibration toggles.
- `C20_PHY_CR3_RAWLANEAONX_DIG_TX_*`: always-on TX firmware state, SRAM recovery controls, startup/continuous algorithm skip flags, fast flags, high-power protection override, lane transceiver mode, init power-up done, MPLLA/MPLLB DCC bank values, and calibration-done status.

Dependencies and integration role:

- This header has no functions or types in the visible chunk; it is pure preprocessor data.
- It is intended to be included by AMD DRM/DCN register access code that composes register values using these shifts and masks.
- The naming suggests it pairs with address-definition headers for the same ASIC block; this file supplies field layout, not register addresses.
- Driver code likely uses these macros through common register helpers that apply mask/shift values for MMIO or indirect PHY register access.

Risks:

- Bitfield correctness is critical: a wrong mask or shift can silently program adjacent hardware fields, especially because many registers contain override-enable bits next to override values.
- Reserved masks are defined but do not enforce reserved-bit preservation by themselves; callers must avoid writing reserved bits unless helpers preserve register contents.
- Many status/clear interrupt registers use similar names; confusing `*_IRQ`, `*_IRQ_CLR`, masks, and enable flags could leave interrupts uncleared or disabled.
- The chunk begins and ends mid-file, so include guards, surrounding ASIC families, and complete macro continuity are not visible here.
- Repeated one-bit skip/fast calibration controls are easy to misuse during bring-up because disabling calibration may only be safe for specific hardware states.

Study notes:

- Read macro names by hierarchy: `C20_PHY_CR3` identifies the PHY/channel region, `RAWLANEX` or `LANEX` identifies lane scope, then `DIG_TX`, `DIG_RX`, `FSM`, or `AONX` identifies the sub-block.
- For a field, use `value << *_SHIFT` and mask with `*_MASK`; do not assume field width from the name alone.
- Override registers usually need both value and enable bits set consistently.
- IRQ handling code should distinguish mask bits, enable bits, status bits, and clear bits even when the event names match.
- Calibration-related fields dominate this chunk: DCC, AFE, DFE, IQ, CTLE, VCO/CDR, termination, and margining are all represented as hardware-controlled or firmware-controlled register fields.
