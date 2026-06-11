## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`

This chunk is a generated register-field definition slice for the DWC E12MP PHY inside AMD NBIO/DRM support. It does not contain logic; it exposes bit positions and masks for programming per-lane TX/RX PHY registers. The visible region is dominated by `LANE1` and then mirrored `LANE2` definitions, so its main purpose is to let driver code pack/unpack hardware register fields without hardcoding bit layouts.

Important symbol patterns:
- Every field is emitted as `__FIELD__SHIFT` and `__FIELD_MASK`, intended for standard bitfield composition like `(val << SHIFT) & MASK`.
- Prefixes encode hierarchy: `DWC_E12MP_PHY_X4_NS_X4_3_LANE{N}_{DIG|ANA}_...`, which identifies PHY instance, lane, digital vs analog block, register, and field.
- Visible register families include:
  - TX power-state and timing controls: `DIG_TX_PWRCTL_TX_PSTATE_P{0,P0S,P1,P2}`, `TX_PWRUP_TIME_{0..3}`.
  - RX power-state and timing controls: `DIG_RX_PWRCTL_RX_PSTATE_*`, `RX_PWRUP_TIME_*`, `RX_PWRUP_CTL_0`.
  - Test/loopback/BERT controls: `DIG_TX_LBERT_CTL`, `DIG_RX_LBERT_CTL`, `DIG_RX_LBERT_ERR`.
  - RX VCO/CDR/DPLL controls and status: `DIG_RX_VCOCAL_*`, `DIG_RX_CDR_*`, `DIG_RX_DPLL_FREQ*`.
  - RX adaptation/equalization controls: `DIG_RX_ADPTCTL_ADPT_CFG_*`, reset/status registers for ATT/VGA/CTLE/DFE taps.
  - Analog override and measurement paths: `DIG_ANA_*`, `ANA_TX_*`, `ANA_RX_*`, status/ATB/calibration registers.
  - ASIC override interfaces for lane bring-up or forced settings: `DIG_ASIC_*_{OVRD_IN,OVRD_OUT,ASIC_IN,ASIC_OUT}`.

Dependencies and integration role:
- This header depends on companion code that knows register addresses; this file only defines field layout, not register offsets or accessors.
- It is integration glue between AMD DRM/NBIO driver code and PHY hardware programming sequences such as lane power transitions, equalization tuning, calibration, loopback, and diagnostics.
- The repeated lane-specific blocks indicate call sites likely select a lane and then use the corresponding macros to drive per-lane register writes.

Risks visible in this chunk:
- Many `RESERVED_*` fields are explicitly defined; callers must preserve or zero them correctly to avoid undefined hardware behavior.
- The amount of lane duplication is large; manual use is error-prone, especially when switching between `LANE1` and `LANE2`.
- Power-state/timing fields are tightly coupled. Writing mismatched `PSTATE`, `*_TIME_*`, or override bits can easily break bring-up or low-power transitions.
- Override registers (`*_OVRD_*`) can bypass normal sequencing and are high risk outside controlled init/debug paths.
- This chunk is partial: it starts mid-definition and ends mid-symbol (`...DFE_BYPASS_EVEN_VDAC_OFST` for `LANE2`), so it should not be treated as a complete inventory.

Study notes:
- Read these macros by register family, not individually; the naming is systematic.
- `PSTATE` groups describe which analog/digital subblocks are enabled in each power state.
- `*_TIME_*` groups define ordering/delay knobs for safe sequencing.
- `VCOCAL`, `CDR`, `DPLL`, and `ADPTCTL` blocks map to clock recovery and receiver equalization/calibration.
- `ANA_STATUS_*` and `*_STAT_*` registers are the main observability points for debugging the corresponding control blocks.
- Because this is generated hardware description data, correctness issues here would usually come from using the wrong macro, wrong lane, or clobbering reserved bits rather than from algorithmic bugs inside the file itself.
