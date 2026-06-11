## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

This chunk is a generated-style AMD DCN 3.2 register bitfield header. It defines `_SHIFT` and `_MASK` macros for 16-bit register fields under `C20_PHY_CR2_RAWLANE1_*` and the beginning of `C20_PHY_CR2_RAWLANE2_*`, mostly for display PHY raw lane digital TX/RX control, firmware/PCS/PMA crossbar handshakes, interrupt state, calibration controls, and embedded FSM controls.

Important symbol families:

- `C20_PHY_CR2_RAWLANE{1,2}_DIG_TX_PCS_XF_*`: TX PCS crossbar inputs/outputs, override controls, lane link number, loopback enables, reset/request/ack handshakes, context config fields such as `RATE`, `WIDTH`, `MPLLB_SEL`, `VBOOST_EN`, `IBOOST_LVL`, `TERM_CTRL`, and DCC settings.
- `C20_PHY_CR2_RAWLANE{1,2}_DIG_TX_FW_XF_*`: TX firmware-facing controls for reset/request, rate, P-state, lane number, PLL selection/state, deskew, TX clock enable, and ack.
- `C20_PHY_CR2_RAWLANE{1,2}_DIG_TX_IRQ_CTL_*`: TX interrupt mask/enable/status/clear fields for rate, request, reset, loopback enable/disable, retune, termination control, and lane transceiver mode.
- `C20_PHY_CR2_RAWLANE{1,2}_DIG_TX_CTL_*`: TX FSM/clock/calibration status and controls, including RX detect permissions by power state, lane IRQ enables, term code, firmware power-up done, and MPLLA/MPLLB restore calibration enables.
- `C20_PHY_CR2_RAWLANE{1,2}_DIG_RX_PCS_XF_*`: RX PCS crossbar controls, including reset/request, P-state, data enable, invert, CDR SSC, adapt request/progress, margin IQ/VDAC, recalibration, loopback, context selection, and RX equalization context config.
- `C20_PHY_CR2_RAWLANE{1,2}_DIG_RX_FW_XF_*`: RX firmware-facing controls for reset/request, P-state/rate/width overrides, DFE bypass, adapt request, delta IQ, RX valid override, adaptation FOM, TX pre/main/post direction hints, and RX clock enables.
- `C20_PHY_CR2_RAWLANE1_DIG_RX_IRQ_CTL_*`: RX interrupt mask/enable/status/clear fields for request, rate, P-state, adaptation, reset, termination, and margining lifecycle events.
- `C20_PHY_CR2_RAWLANE1_DIG_RX_CTL_*`: RX runtime/adaptation observability and control fields such as term code, adapt mode/selection, PPM drift, CDR detect status, PMA misc controls, FOM/readback values, phase-adjust tables, margin deltas, and IQ code read/write.
- `C20_PHY_CR2_RAWLANE1_DIG_FSM_*`: PHY firmware/FSM debug and control fields: jump address/bank, override enable, breakpoints, memory address monitor, FSM status bits, firmware config stage, scratch registers, CR locks, fast-path controls, and many skip-calibration toggles.

Dependencies are implicit: these macros only provide constants. They are expected to be consumed by AMDGPU/DCN register access helpers elsewhere, typically by combining a register value with `*_MASK` and `*_SHIFT` to read, write, or compose specific hardware fields. This chunk does not include include guards, register addresses, access functions, or call sites.

Integration role: this file is part of the low-level hardware ABI between the AMD DRM driver and DCN 3.2 display PHY registers. The naming maps directly to hardware register blocks and lanes, so higher-level display link training, PHY initialization, firmware sequencing, interrupt handling, retuning, equalization, and margining code can avoid hard-coded bit positions.

Risks:

- These values are hardware-contract constants; wrong masks or shifts can silently program the wrong PHY bit and cause display link failures, training instability, bad calibration, or interrupt storms.
- Many fields are paired override-value and override-enable bits. Setting a value without the corresponding `*_OVRD_EN`, or leaving override bits enabled after diagnostics, can alter normal firmware/PCS/PMA behavior.
- Reserved masks are defined but should generally not be written as active fields unless the surrounding driver deliberately preserves existing register values.
- Lane duplication is highly repetitive. RAWLANE1 and RAWLANE2 fields mostly mirror each other, making copy/paste drift hard to spot.
- The chunk begins mid-define and ends mid-line, so file-level structure and complete RAWLANE2 coverage are not visible here.

Study notes:

- Treat the suffix pattern as the key schema: `REGISTER__FIELD__SHIFT` gives the bit offset, and `REGISTER__FIELD_MASK` gives the already-positioned mask.
- Most registers in this chunk appear 16-bit wide, with masks ending in `L`.
- `PCS_XF`, `FW_XF`, and `PMA_XF` indicate different crossbar/control interfaces between PCS, firmware, and PMA domains.
- `IRQ_*` blocks commonly come in mask, enable, status, and clear variants.
- `CNTX_CFG_*` blocks hold per-context lane configuration values used for rate/width/equalization/calibration state.
- FSM `FAST_*` and `SKIP_*` macros are likely diagnostic or bring-up controls; they deserve extra caution because they bypass normal calibration or sequencing.
