## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

This chunk is a generated-style AMD DCN 3.2.0 ASIC register bitfield header. It defines `#define` constants for register field shifts and masks, mostly for `C20_PHY_CR0_RAWLANE0` and the beginning of `C20_PHY_CR0_RAWLANE1`. The visible fields are 16-bit-style masks using `L` suffix constants and follow the naming pattern:

`REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.

Important symbol groups visible:

- TX PCS transfer interface fields: `DIG_TX_PCS_XF_*`
  - Input/override/output handshake: `RESET`, `REQ`, `ACK`, `*_OVRD_EN`.
  - Link/lane controls: `PSTATE`, `LPD`, `DATA_EN`, `INVERT`, `CLK_RDY`, `BEACON_EN`, `MPLL_EN`, `MSTR_MPLLA_STATE`, `MSTR_MPLLB_STATE`, `DETRX_REQ`, deskew and recalibration controls.
  - Context configuration: `RATE`, `WIDTH`, `ALIGN_WIDE_XFER_EN`, `MPLLB_SEL`, `VBOOST_EN`, `IBOOST_LVL`, `TERM_CTRL`, `DCC_*`, `TX_UNIQUE_ID`.

- TX firmware/PMA/control/IRQ fields:
  - `DIG_TX_FW_XF_*` mirrors firmware-side reset/request/rate/clock/MPLL controls.
  - `DIG_TX_IRQ_CTL_*` defines masks, enables, status, and clear bits for TX rate/request/reset, loopback, retune, termination, and lane transceiver mode IRQs.
  - `DIG_TX_CTL_*` includes FSM IRQ enables, clock select, termination code, firmware power-up done, and MPLLA/MPLLB restore calibration controls.
  - `DIG_TX_PMA_XF_*` covers PMA lane overrides, supervisor state, request/reset overrides, retune request/ack.

- RX PCS/FW/control/IRQ fields:
  - `DIG_RX_PCS_XF_*` covers RX reset/request/ack, `PSTATE`, `LPD`, `DATA_EN`, `INVERT`, CDR SSC, adaptation, margining, recalibration, loopback, and context select.
  - RX context config fields include equalization and CDR settings: `EQ_ATT_LVL`, `EQ_VGA_GAIN`, `EQ_CTLE_*`, `EQ_DFE_TAP1`, `DFE_BYPASS`, `ADAPT_*`, `CDR_VCO_CONFIG`, `RATE`, `WIDTH`, `REF_LD_VAL`, `VCO_LD_VAL`, `SIGDET_*`, `TERM_CTRL`, `DCC_BYPASS`, `ADAPT_CONT`, `OFFCAN_CONT`, `UNIQUE_ID`.
  - `DIG_RX_FW_XF_*` exposes firmware override/input/output, adaptation ack/FOM, TX pre/main/post direction hints, and RX clock enables.
  - `DIG_RX_IRQ_CTL_*` defines RX IRQ masks/enables/status/clear bits for request/rate/pstate/adaptation/reset/termination and margin events.
  - `DIG_RX_CTL_*` provides status/control fields for termination code, continuous calibration/adaptation status, PPM drift, CDR detect state, PMA misc controls, adaptation mode overrides, FOM/reference-error/IQ/phase-adjust/margin data, and RX FSM IRQ enables.

- FSM/debug/calibration fields:
  - `DIG_FSM_FSM_OVRD_CTL`, `FSM_JMP_BANK`, `FSM_STATUS_MON`, `FSM_FW_CFG_STAGE`, `FSM_FW_SCRATCH_0..11`, locks, fast-path flags, and many `SKIP_*_CAL` / `SKIP_*_ADAPT` controls for TX/RX calibration phases.
  - Visible support for breakpoints and memory/status monitoring: `DIG_FSM_MEM_BREAKPOINT_0/1`, `DIG_FSM_MEM_ADDR_MON`, `DIG_FSM_STATUS_MON`.

Dependencies are implicit C preprocessor consumers: driver code can combine these masks/shifts with register read-modify-write helpers. This chunk itself declares no functions, types, includes, or runtime logic. It depends on matching register address definitions elsewhere and on callers using the exact generated names.

Integration role: this header is a low-level ABI-like contract between AMD display driver code and DCN 3.2.0 hardware register layouts. Higher-level PHY/link training, firmware handoff, calibration, interrupt handling, margining, and debug paths can use these constants to isolate bitfields without hard-coding numeric masks locally.

Risks and cautions:

- The file is generated-looking and highly repetitive; manual edits are risky because a single wrong shift/mask can silently corrupt hardware programming.
- Many fields are per-lane duplicates. Lane 0 and lane 1 definitions are nearly identical in this chunk, so copy/paste drift is a key review risk.
- Reserved fields are explicitly named and masked; callers should preserve reserved bits during writes unless hardware documentation says otherwise.
- The chunk starts mid-definition and ends mid-definition, so file guards, includes, complete lane coverage, and final macro state are not visible here.
- Several controls affect calibration, reset, PLL/MPLL state, IRQ masking/clearing, and firmware handshakes; misuse could cause link bring-up failures or hard-to-debug display instability.

Study notes: treat the prefix hierarchy as the map: `C20_PHY_CR0` -> raw lane -> digital TX/RX/firmware/PMA/FSM block -> register -> field. For understanding driver call sites, search by the register stem, not individual mask values, because these macros are intended to be consumed through structured register access helpers.
