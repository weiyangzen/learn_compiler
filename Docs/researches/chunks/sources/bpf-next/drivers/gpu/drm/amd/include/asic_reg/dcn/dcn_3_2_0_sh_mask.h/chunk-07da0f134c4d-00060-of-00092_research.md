## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

This chunk is a generated-style AMD DCN 3.2 register bitfield header. It defines `#define` constants for register field shifts and masks, mostly for `C20_PHY_CR2_RAWLANEAON0_*` and the beginning of matching `C20_PHY_CR2_RAWLANEAON1_*` PHY lane always-on digital TX/RX controls.

Purpose: provide symbolic bit positions (`__SHIFT`) and bit masks (`_MASK`) for 16-bit hardware registers used by AMDGPU display/PHY code. These macros let C code compose, extract, or update hardware register fields without embedding raw bit constants at call sites.

Important symbols and register groups visible:

- TX firmware/debug/recovery:
  - `DIG_TX_FW_STATES_0/1` exposes firmware state bits and spare state bits.
  - `DIG_TX_MEM_BREAKPOINT_2` defines a 14-bit breakpoint address plus enable bit.
  - `DIG_TX_SRAM_REC_*` defines SRAM recovery control, base/address, iteration count, and enable fields.
  - `DIG_TX_CCA_START_LOOP_CNT` and `DIG_TX_CCA_WAIT_CNT` are full 16-bit counter values.
- TX startup/continuous behavior:
  - `DIG_TX_STARTUP_ALGO_CTL_0` and `DIG_TX_CONT_ALGO_CTL_0` expose skip flags for TX DCC startup/rate/continuous calibration.
  - `DIG_TX_FAST_FLAGS_0` exposes fast-path capability/control bits for TX common mode, RX detect, startup calibration, and power-up.
  - `DIG_TX_OVRD_IN_0`, `DIG_TX_IN_0`, `TX_HP_PROT_EN_*`, and `LANE_XCVR_MODE_*` define direct input and override fields.
- TX DCC calibration:
  - Repeated banked groups for `MPLLA` and `MPLLB`, banks `0..3`: `DCC_CTRL_RANGE_BANK_N`, `DCC_FULL_BANK_N`, `DCC_HALF_BANK_N`, and `CAL_DONE_BANK_N`.
  - Aggregate completion/status fields include `DIG_TX_MPLLA_CAL_DONE`, `DIG_TX_MPLLB_CAL_DONE`, and `DIG_TX_CAL_DONE`.
  - Current code registers include `DIG_TX_DCC_CTRL_RANGE_CODE`, `DIG_TX_DCC_CODE`, `DIG_TX_DCC_DIFF_CODE`, `DIG_TX_DCC_CM_CODE`, and `DIG_TX_CAL_BANK_SEL`.
- RX calibration/adaptation:
  - `DIG_RX_STARTUP_CAL_ALGO_CTL_0/1` has many one-bit skip flags for RX AFE/ref/ATT/VGA/CTLE/IQ/PHS/DFE/error/bypass/DCC startup and rate calibrations.
  - `DIG_RX_STARTUP_ADAPT_ALGO_CTL_0` controls skip flags for banked RX AFE/DFE/IQ adaptation, reload, TX inc/dec, FOM, and margining.
  - `DIG_RX_CONT_ALGO_CTL` and `DIG_RX_FAST_FLAGS` cover continuous calibration/adaptation and fast RX paths.
  - Calibration values and offsets include `VGEN_VDAC_OFST`, `SIGDET_CAL`, `AFE_RTRIM`, `REF_*_VDAC_OFST`, many `DFE_*_VDAC_OFST`, `IQ_CAL_*`, and `CAL_IQ_*`.
  - Banked RX DCC/IQ calibration groups repeat for banks `0..3`: `RX_DCC_CTRL_RANGE_BANK_N`, `RX_DCC_FULL_*_BANK_N`, `RX_DCC_HALF_*_BANK_N`, `RX_IQ_CAL_BANK_N`, and `RX_CAL_DONE_BANK_N`.
  - Adaptation output groups include `RX_ADPT_ATT_BANK_N`, `RX_ADPT_VGA_BANK_N`, `RX_ADPT_CTLE_BANK_N`, `RX_ADPT_DFE_TAP1..5_BANK_N`, tap1 offset subfields, `RX_ADPT_IQ_BANK_N`, `RX_ADPT_REF_ERR_BANK_N`, and `RX_ADAPT_DONE_BANK_N`.
- RX signal detect and overrides:
  - `DIG_RX_OVRD_IN_0`, `DIG_RX_IN_0`, `DIG_RX_OUT_0`, `DIG_RX_OVRD_OUT_0`, and `DIG_RX_PMA_OVRD_OUT_0` define disable/termination/sigdet/vref override paths.
  - `DIG_RX_SIGDET_EN_MASK_CTL`, `DIG_RX_SIGDET_FILT_CTL`, `DIG_RX_CDR_DETECTOR_CTL`, and `DIG_RX_CDR_RECOVERY_TIME` configure signal detect filtering and CDR behavior.
- Lane duplication:
  - The same macro families appear first for `RAWLANEAON0`, then repeat for `RAWLANEAON1`. The chunk cuts off mid-definition at `C20_PHY_CR2_RAWLANEAON1_DIG_RX_ADPT_IQ_BANK_0__RX_ADPT_IQ_VLD__SHIFT`.

Dependencies and integration role: this file has no functions, types, includes, or executable logic in the visible chunk. It is intended to be included by AMD display driver register-access code alongside address-definition headers. The naming convention pairs each hardware register field with a shift and mask so call sites can use common register macros to pack/unpack values.

Risks:

- These constants are hardware ABI: incorrect masks or shifts can silently program the wrong PHY bits.
- Reserved fields are explicitly masked; writers should preserve reserved bits unless the surrounding register API guarantees read-modify-write behavior.
- Many repeated bank/lane definitions are mechanically similar, increasing copy/paste or generation drift risk.
- Mask literals use `L` suffix and mostly assume 16-bit register fields; consumers should avoid sign/width surprises when combining with wider register values.

Study notes: treat this as source-of-truth register metadata, not algorithmic code. The useful way to read it is by register family: TX control/calibration, RX startup/continuous calibration, RX adaptation banks, and override/status paths. For compiler or tooling study, this is a large macro-only header with highly regular symbol names, useful for testing preprocessing, token volume, identifier handling, and generated-header indexing.
