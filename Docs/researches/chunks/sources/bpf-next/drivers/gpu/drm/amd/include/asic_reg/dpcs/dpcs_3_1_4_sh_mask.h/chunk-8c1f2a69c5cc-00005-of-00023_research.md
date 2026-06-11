## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield header for DPCS 3.1.4. It defines C preprocessor macros for register field shifts and masks, mostly 16-bit register layouts under `DPCSSYS_CR0_RAWLANE*`. The visible content is data-only: no functions, types, includes, or executable logic.

Important symbol patterns:
- Each register block is introduced by a `//DPCSSYS_...` comment.
- Fields are exposed as paired macros:
  - `...__FIELD__SHIFT`
  - `...__FIELD_MASK`
- Masks use `L`-suffixed hex constants, typically covering 16-bit register words.
- Reserved fields are explicitly represented with `RESERVED...` masks and shifts.

Major visible register groups:
- `RAWLANE2` tail: PCS override/status fields for TX/RX, ATE override inputs, MPLL loop control, RX valid override, and TX loopback/data override.
- `RAWLANE3`: broad PCS/PMA/FSM/IRQ/TX/RX control definitions.
  - PCS TX/RX override and PCS input/output handshake bits: `RESET`, `REQ`, `ACK`, `PSTATE`, `RATE`, `WIDTH`, `LPD`, `MPLL_EN`, `MPLLB_SEL`.
  - RX adaptation/equalization fields: `ADAPT_REQ`, `ADAPT_CONT`, `OFFCAN_CONT`, `RX_ADAPT_FOM`, `EQ_ATT_LVL`, `EQ_VGA*_GAIN`, `EQ_CTLE_*`, `DFE_TAP1`.
  - FSM controls/status: `FSM_OVRD_CTL`, `FSM_STATUS_MON`, many `FAST_RX_*`, `FAST_TX_*`, calibration/status flags, lock bits, OCLA controls.
  - IRQ fields and clear/mask registers for RX/TX reset/request/rate/pstate/adapt events, lane mode events, PH2 calibration, loopback, and DCC on-demand.
  - PMA interface override fields for MPLL lane enable, supervisor state, TX/RX request/reset/data enable, loopback, MPHY/PWM controls, RX adaptation phase map.
  - TX/RX controller registers such as `TX_FSM_CTL`, `TX_CLK_CTL`, `RX_FSM_CTL`, `RX_LOS_MASK_CTL`, and data-enable override timing.
- `RAWAONLANE0`, `RAWAONLANE1`, and beginning of `RAWAONLANE2`: always-on lane analog/adaptation/calibration/status macros, largely repeated per lane.
  - Adaptation readouts: `RX_ADPT_IQ`, `RX_ADPT_ATT`, `RX_ADPT_VGA`, `RX_ADPT_CTLE`, `RX_ADPT_DFE_TAP*`.
  - Signal detect and VREF/calibration controls: `RX_SIGDET_*`, `RX_VREFGEN_EN`, `CAL_*`, `RX_DCC_CAL_*`.
  - Fast calibration flags: `FAST_FLAGS`, `FAST_FLAGS_2`.
  - Lane common calibration status: `LANE_CMNCAL_MPLL_STATUS`, `LANE_CMNCAL_RCAL_STATUS`.
  - Generic firmware/adaptation configuration: `FW_ADPT_CONFIG`, `FW_CALIB_CONFIG`.

Dependencies and integration role:
- This header is intended to be consumed by AMD DRM driver code or generated register access helpers that need symbolic bit positions for MMIO/register programming.
- It depends on callers combining these macros with register address definitions from nearby ASIC register headers; this file only supplies field-level shifts and masks.
- The naming convention encodes hardware block, lane, register, and field, allowing mechanically generated register access code to select per-lane fields without hand-written bit constants.

Risks:
- The chunk begins mid-definition (`AWLANE2...`) and ends mid-register family, so surrounding guard/include context and complete lane coverage are not visible.
- These constants are hardware ABI-like definitions. Incorrect shifts or masks can silently corrupt register programming, especially for power, PLL, reset, signal-detect, loopback, and calibration fields.
- Many register layouts are repeated across lanes; copy-generation errors would be hard to spot manually because names differ only by lane number.
- Reserved masks are present but semantics are not documented here. Callers must avoid writing reserved bits unless the corresponding hardware documentation requires preserved values.
- Several control pairs follow `*_OVRD_VAL` plus `*_OVRD_EN`; using a value bit without the enable bit, or leaving an override enabled, could change PHY behavior during normal operation.

Study notes:
- Treat this file as register schema, not business logic.
- For any driver code using these macros, verify both mask and shift are applied together, usually by clearing `MASK` then inserting `(value << SHIFT) & MASK`.
- Pay attention to lane namespace: `RAWLANE3` and `RAWAONLANE*` are separate blocks and should not be mixed.
- The `FAST_*`, `DCC`, `CMNCAL`, `RTUNE`, `SIGDET`, and `MPLL` symbols point to calibration and PHY bring-up paths, which are likely sensitive to sequencing.
- The repeated lane structure can be useful for comparing generated definitions across lanes, but conclusions about unavailable lane sections should not be drawn from this chunk alone.
