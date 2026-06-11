## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

Partial-view note: this chunk is a pure register-field metadata header for AMD DCN 3.2.0 display PHY blocks. It defines `__SHIFT` and `__MASK` macros for packed hardware bitfields, not executable logic. The visible scope is centered on `C20_PHY_CR4_RAWLANEX_*` and `C20_PHY_CR4_RAWLANEAONX_*` registers, covering TX/RX lane control, firmware/PCS/PMA cross-interface handshakes, IRQs, FSM controls, and calibration/adaptation state.

Purpose:
- Provide compile-time constants for extracting/inserting register fields in MMIO-backed PHY control registers.
- Encode the software-visible contract for per-lane TX/RX bring-up, override paths, rate/width/pstate selection, adaptation, margining, DCC/IQ calibration, and FSM debug/override.

Important symbol families/configuration:
- Naming scheme is uniform: `REG__FIELD__SHIFT` and `REG__FIELD__MASK`.
- TX handshake/control groups: `DIG_TX_FW_XF_*`, `DIG_TX_PMA_XF_*`, `DIG_TX_CTL_*`, `DIG_TX_IRQ_CTL_*`.
- RX handshake/control groups: `DIG_RX_PCS_XF_*`, `DIG_RX_FW_XF_*`, `DIG_RX_PMA_XF_*`, `DIG_RX_CTL_*`, `DIG_RX_IRQ_CTL_*`.
- RX context/equalization tuning tables: `DIG_RX_PCS_XF_CNTX_CFG_[0-8]` hold EQ, CTLE, DFE, CDR, rate, width, sigdet, term, offcan/adapt-cont, and unique-ID fields.
- FSM/debug groups: `DIG_FSM_*` expose jump/override control, breakpoints, scratch registers, lock bits, fast-mode flags, skip bits for many startup/continuous calibration phases, and status monitors.
- Always-on/raw lane extensions: `RAWLANEAONX_*` add startup/continuous algorithm control, fast flags, DCC banked calibration results, MPLLA/MPLLB calibration state, TX/RX bank selectors, and banked RX adaptation outputs.

Dependencies and integration role:
- This header is data-only and is meant to pair with companion register-address headers and low-level MMIO read/modify/write helpers elsewhere in the AMD DRM/DCN stack.
- The macros likely feed generic field-pack/unpack code during PHY initialization, link training, interrupt servicing, calibration sequencing, firmware/FSM coordination, and diagnostics.
- Banked symbols (`*_BANK_[0-3]`, `*_CAL_BANK_SEL`) imply higher-level code must select calibration banks before reading/writing associated values.

Risks:
- Heavy reliance on reserved-bit masks means callers must preserve unknown bits; careless writes can corrupt hardware state.
- The header offers no type safety or semantic grouping beyond names; confusing similarly named `OVRD`, `IN`, `OUT`, `ACK`, `REQ`, `CLR`, and `DONE` fields is easy.
- Many status/control pairs are mirrored across TX/RX and startup/continuous paths, which raises copy/paste risk in driver code.
- Banked calibration/adaptation registers are especially error-prone: reading the wrong bank can silently produce valid-looking but incorrect tuning data.
- This appears generated; if silicon docs and generated headers diverge, debugging would be difficult because the file has no inline rationale.

Study notes:
- Read this as a hardware map, not business logic.
- The most useful anchor groups in this chunk are: IRQ control, `*_FSM_CTL`, `*_OVRD_*`, `CNTX_CFG_*`, `FAST_*`, `SKIP_*`, and `*_CAL_DONE*`.
- The `RAWLANEX` block looks like live per-lane digital PHY control/status, while `RAWLANEAONX` extends into always-on/startup-calibration state and banked adaptation outputs.
- When tracing driver behavior, match any register write sequence against these macros to determine which lane state machine phase or calibration sub-block is being manipulated.
