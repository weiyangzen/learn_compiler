## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`

This chunk is a register bitfield mask/shift header for AMD NBIO 6.1 GPU/PCIe PHY programming. It contains only C preprocessor constants: each hardware register field gets a `__SHIFT` value and a matching `_MASK` value, mostly for 16-bit register layouts.

Purpose:
- Defines bit positions and masks for DWC E12MP PHY X4 lane registers.
- Visible coverage starts in lane 1 analog TX/RX fields, then extensively covers lane 2 digital ASIC, analog TX/RX, power, calibration, adaptation, status, CDR/DPLL, LBERT, and statistics fields.
- The end of the chunk begins lane 3 digital ASIC definitions.

Important symbol patterns:
- Register namespace prefix: `DWC_E12MP_PHY_X4_NS_X4_0_...`.
- Field constants follow:
  - `REGISTER__FIELD__SHIFT`
  - `REGISTER__FIELD_MASK`
- Most masks are 16-bit values with `L` suffix, for example `0x00FEL`, `0x8000L`, `0xFFFFL`.
- Reserved fields are explicitly represented, such as `RESERVED_15_8`, `RESERVED_15_12`, and similar.
- Repeated lane families appear:
  - `LANE1_ANA_TX_*`, `LANE1_ANA_RX_*`
  - `LANE2_DIG_ASIC_*`
  - `LANE2_DIG_TX_PWRCTL_*`
  - `LANE2_DIG_RX_PWRCTL_*`
  - `LANE2_DIG_RX_VCOCAL_*`
  - `LANE2_DIG_RX_CDR_*`
  - `LANE2_DIG_RX_ADPTCTL_*`
  - `LANE2_DIG_ANA_*`
  - beginning of `LANE3_DIG_ASIC_*`

Key functional areas visible:
- TX override/control: clock readiness, reset, invert, data enable, request, low-power detect, pstate, rate, width, PLL select, RX detect request, TX cursor controls, iboost/vboost, pre/post/main cursor override.
- RX override/control: reset, invert, data enable, request, pstate, rate, width, loopback, CDR tracking, SSC, align, LOS threshold, termination, adaptation enable.
- Analog test/measurement: ATB muxes, analog calibration muxes, scope controls, VCO counters, DAC controls, slicer controls, IQ phase/sense controls.
- Power sequencing: per-P-state TX/RX enable masks and timing fields for refgen, clocks, VCM hold, RX detect, reset, serial enable, LOS, DCC, VREG, CDR, deserializer.
- Calibration/status: RX VCO calibration controls and status, DPLL frequency bounds, adaptation status for ATT/VGA/CTLE/DFE taps, sample/stat counters.
- Diagnostic/test logic: LBERT TX/RX controls and error count, RX stat match/control/counter registers.

Dependencies and integration role:
- This header has no executable logic and no includes in the visible chunk.
- It is intended to be consumed by AMD DRM driver code that performs register read/modify/write operations using these masks and shifts.
- It likely pairs with address-definition headers elsewhere; this file only defines field layout, not register addresses or accessor functions.
- Correctness depends on exact hardware register specs. The constants act as an ABI-like contract between driver code and GPU hardware.

Risks:
- Any incorrect mask or shift can silently program the wrong PHY bits, affecting PCIe/link bring-up, power state transitions, calibration, or signal integrity.
- Reserved masks are present; driver code should avoid writing arbitrary values into reserved fields unless required by hardware tables.
- Many repeated lane definitions are near-identical. Manual edits risk lane copy/paste drift, especially between `LANE2` and `LANE3`.
- Some field names look abbreviated or hardware-generated, such as `shor_en_reg`, `PTTRN`, `PHUG`, `FRUG`; consumers need hardware documentation or adjacent driver usage to interpret semantics safely.
- Multi-bit fields require masking plus shifting; callers must not write raw unbounded values.

Study notes:
- Treat this as generated hardware interface data, not handwritten driver logic.
- When tracing behavior, search for these exact macros in AMDGPU NBIO/PHY initialization and link-training code.
- Pay attention to enable/override pairs: many registers have both a value bit and an `ovrd_*` or `*_OVRD_EN` bit.
- For debugging link or PHY issues, the visible status fields of interest include `RX_ANA_LOS`, `RX_VCO_CAL_DONE`, `VCOCLK_TOO_FAST`, `RX_VCO_CORRECT`, `RX_VCO_UP`, `ACK`, `LOS`, `VALID`, `ADAPT_STS`, and LBERT error count fields.
