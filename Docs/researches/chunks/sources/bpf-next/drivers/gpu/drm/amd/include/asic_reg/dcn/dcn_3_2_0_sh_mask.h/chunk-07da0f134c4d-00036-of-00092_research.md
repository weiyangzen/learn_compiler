## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

This chunk is a generated-style AMD DCN 3.2.0 register bitfield header. It defines `#define` constants for register field shifts and masks, almost entirely for `C20_PHY_CR0_*` PHY control/status registers. The visible slice covers RX analog controls, raw lane TX/RX PCS/PMA firmware interfaces, IRQ registers, calibration/status registers, and FSM/firmware scratch/config controls.

Important symbols are uniformly named as:

- `REGISTER__FIELD__SHIFT`: bit offset for a field.
- `REGISTER__FIELD_MASK`: bit mask for the same field.
- Masks are mostly 16-bit values with `L` suffix, e.g. `0x0001L`, `0xFFFEL`, `0xFFFFL`.

Major visible groups:

- `C20_PHY_CR0_LANEX_DIG_ANA_XF_RX_*`: RX analog AFE/IQC/CDR/sampler/status fields, including loopback, DFE, AFE update, term code, CREG registers, and RX status inputs/outputs.
- `C20_PHY_CR0_RAWLANEX_DIG_TX_PCS_XF_*`: TX PCS control handshakes and context configuration: reset/request/ack, pstate, low-power detect, data enable, lane link number, rate, width, MPLL selection, DCC, term control, and unique ID.
- `C20_PHY_CR0_RAWLANEX_DIG_TX_FW_XF_*`: TX firmware-facing overrides and handshakes for reset/request, pstate, rate, MPLL, lane deskew, lane number, and ack.
- `C20_PHY_CR0_RAWLANEX_DIG_TX_IRQ_CTL_*`: TX IRQ masks, enables, status, and clear bits for rate, reset, request, loopback enable/disable, retune, term control, and lane transceiver mode.
- `C20_PHY_CR0_RAWLANEX_DIG_RX_PCS_XF_*`: RX PCS overrides/config for pstate, data, invert, CDR SSC, adapt requests, margining IQ/VDAC, recalibration, loopback, EQ/DFE/CDR context configuration, rate/width, signal detect thresholds, and unique ID.
- `C20_PHY_CR0_RAWLANEX_DIG_RX_FW_XF_*`: RX firmware handshakes plus adaptation result fields such as `ADAPT_ACK`, `ADAPT_FOM`, TX preset direction hints, and RX clock control.
- `C20_PHY_CR0_RAWLANEX_DIG_RX_IRQ_CTL_*`: RX IRQ masks/enables/status/clear fields for reset, request, rate, pstate, adaptation, term control, and margining lifecycle events.
- `C20_PHY_CR0_RAWLANEX_DIG_FSM_*`: FSM override/debug controls, jump address/bank, breakpoints, memory/status monitors, firmware scratch registers, lock bits, fast-path flags, and many skip-calibration controls.
- `C20_PHY_CR0_RAWLANEAONX_DIG_TX_*`: always-on TX firmware/calibration state, SRAM recovery controls, DCC calibration banks for MPLLA/MPLLB, calibration done flags, lane mode, disable override, and startup/continuous algorithm skip controls.

Dependencies are implicit preprocessor use only: this file contributes constants consumed by AMDGPU/DCN register access code elsewhere. There are no functions, structs, includes, or runtime dependencies visible in this chunk. Integration likely relies on exact macro names matching companion register address headers and driver helper macros that combine masks/shifts for MMIO bit manipulation.

Key risks:

- These constants are hardware ABI-like data. A wrong shift or mask can program the wrong PHY bit and cause display link training, calibration, clocking, loopback, or interrupt behavior failures.
- Many fields are single-bit enable/override pairs; confusing `*_OVRD_VAL` with `*_OVRD_EN` would silently alter hardware control ownership.
- Reserved masks are defined explicitly. Driver writes should preserve reserved bits unless hardware documentation says otherwise.
- Several register families repeat similar concepts across PCS, PMA, FW, RX, TX, MPLLA/MPLLB, and banked calibration registers; copy/paste mistakes are easy.
- The chunk begins and ends mid-file, so header guards, includes, earlier/later register groups, and complete macro coverage are not visible.

Study notes:

- Treat this as generated register metadata, not handwritten logic.
- Read names right-to-left: register block first, then field, then whether the macro is a `SHIFT` or `MASK`.
- Most registers appear 16-bit wide based on masks topping out at `0xFFFFL`.
- Useful conceptual clusters are handshakes (`RESET`, `REQ`, `ACK`), overrides (`*_OVRD_*`), calibration (`CAL`, `DCC`, `RTUNE`), adaptation/margining (`ADAPT`, `MARGIN_*`, `FOM`), and FSM debug/skip controls.
- When using these macros, pair each field’s mask with its matching shift from the exact same register prefix.
