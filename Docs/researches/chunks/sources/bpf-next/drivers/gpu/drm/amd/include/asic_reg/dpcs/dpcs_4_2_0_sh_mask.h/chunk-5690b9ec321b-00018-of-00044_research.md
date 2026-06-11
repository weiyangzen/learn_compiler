## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`

This chunk is a generated AMDGPU ASIC register bitfield header for DPCS 4.2.0. It defines `#define` constants for register field shifts and masks, not executable logic. The visible portion covers DPCS PHY/supervisor, MPLL, lane TX/RX, power-control, calibration, adaptation, statistic, and analog override/status registers.

Important symbol patterns:

- Every field is represented as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- Most visible registers are 16-bit wide, with masks such as `0x0000FFFFL`, `0x0000FF00L`, or reserved upper-bit masks.
- Repeated A/B MPLL blocks appear for `MPLLA` and `MPLLB`, including analog controls, digital power control, lock/status, timers, DAC range/output, SSC spread type, and override outputs.
- Lane-generic blocks use `DPCSSYS_CR1_LANEX_*`, implying macro definitions shared across physical lanes.
- TX/RX override paths define both override input/output fields and raw ASIC input/output fields, for example `ASIC_TX_OVRD_IN_*`, `ASIC_RX_OVRD_IN_*`, `ASIC_TX_ASIC_IN_*`, and `ASIC_RX_ASIC_OUT_*`.
- Power state configuration is split across TX and RX P-states: `TX_PSTATE_P0`, `P0S`, `P1`, `P2`, and corresponding RX P-state registers.
- Calibration/adaptation fields cover VCO calibration, CDR/DPLL settings, RX adaptation thresholds, DFE taps, CTLE/VGA/ATT status, DAC controls, and statistic counters.

Dependencies are implicit: driver C code must include this header alongside matching register address definitions, then use these masks/shifts with AMDGPU register access helpers. The header itself has no includes or types in the visible chunk, and depends on C preprocessor consumers interpreting `L`-suffixed integer masks correctly.

Integration role: this file is part of the hardware ABI layer between the AMD DRM driver and a specific display/PHY block revision. It lets higher-level driver code construct read-modify-write operations without hard-coding bit positions. The naming strongly suggests pairing with generated `_offset.h` or register address headers for DPCS 4.2.0.

Risks:

- These constants are hardware-contract values; manual edits can silently break PHY bring-up, link training, power sequencing, calibration, or diagnostics.
- Many fields are override enables paired with override values. Setting value bits without the corresponding `*_OVRD_EN` field may have no effect; setting override enables incorrectly may bypass normal hardware state machines.
- Reserved masks are visible and should generally be preserved during read-modify-write operations.
- Some names appear typo-like but are likely generated ABI names, such as `ctr_rc_fiter` and `SHIFT_MASTER_LANE_ORVD_EN`; consumers must use the exact generated spelling.
- Several fields span non-byte-aligned ranges, so callers must shift and mask carefully rather than OR raw values directly.

Study notes: read this as a register map, not as driver behavior. The useful mental model is grouped hardware domains: supervisor MPLL A/B control, digital power/timing control, lane TX/RX overrides, TX/RX P-state sequencing, RX VCO/CDR calibration, RX adaptation/statistics, and analog override/status surfaces. For behavior, look for call sites using these macro names with register access helpers.
