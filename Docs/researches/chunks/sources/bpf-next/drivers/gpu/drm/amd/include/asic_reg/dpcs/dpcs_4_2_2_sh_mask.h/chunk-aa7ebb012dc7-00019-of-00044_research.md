## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`

This chunk is a generated-style AMD DPCS 4.2.2 register bitfield header. It defines C preprocessor constants for register field shifts and masks, mostly 16-bit fields, using the naming pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.

Purpose: provide low-level symbolic access to hardware register fields for DPCS system control/status blocks. There are no functions, structs, or runtime logic here; the file is pure register metadata used by code that composes, extracts, or updates MMIO/indirect register values.

Important visible symbol groups:

- `DPCSSYS_CR1_LANEX_DIG_ANA_*`: CR1 lane analog RX/TX controls, calibration, DAC, AFE attenuation/gain, CTLE, scope, slicer, IQ phase, status, termination, signal detect, DCC, loopback, power/clock overrides, ATB measurement, and reserved fields.
- `DPCSSYS_CR1_RAWLANEX_DIG_PCS_XF_*`: raw lane PCS transfer interface fields for TX/RX override inputs, PCS inputs/outputs, adaptation status/FOM, lane numbering, ATE overrides, equalization override fields, termination control, and phase calibration.
- `DPCSSYS_CR1_RAWLANEX_DIG_FSM_*`: finite-state-machine override, monitor, fast calibration/adaptation flags, lock bits, DCC status, OCLA controls, and common calibration status.
- `DPCSSYS_CR1_RAWLANEX_DIG_IRQ_CTL_*`: RX/TX reset/request/rate/adaptation/loopback/DCC interrupt status, clear, and mask bitfields.
- `DPCSSYS_CR1_RAWLANEX_DIG_PMA_XF_*`: PMA-side lane, SUP, TX/RX, MPHY, and adaptation override fields.
- `DPCSSYS_CR1_RAWLANEX_DIG_TX_CTL_*` and `RX_CTL_*`: TX/RX FSM control, clock control, continuous status, data-enable override timing, and OCLA fields.
- `DPCSSYS_CR2_SUP_DIG_*`: CR2 supervisor digital controls for ID code, refclk overrides, MPLLA/MPLLB dividers, HDMI clocks, PLL override inputs, spread-spectrum parameters, fractional-N PLL fields, charge pump settings, SUP override/status, ASIC inputs, bandgap, and level controls.
- `DPCSSYS_CR2_SUP_ANA_*`: supervisor analog prescaler, RTUNE, bandgap, MPLLA miscellaneous/override/ATB fields. The chunk ends mid-definition at `DPCSSYS_CR2_SUP_ANA_MPLLA_ATB2__RE`, so the visible file portion is incomplete.

Dependencies and integration role: this header depends only on the C preprocessor. It is meant to be included by AMD GPU driver code alongside register address definitions. The masks and shifts are the contract between driver bit manipulation code and the hardware register layout; they are ABI-relevant for the device programming interface even though they do not define a software ABI.

Risks:

- The chunk starts and ends mid-file, so surrounding include guards, license text, address definitions, and later fields are not visible.
- Any incorrect mask/shift silently programs the wrong hardware bits. This is especially risky for `OVRD_EN`, reset, clock, power, PLL, calibration, interrupt-clear, and self-clear-disable fields.
- Many fields are marked `RESERVED`, `NC`, or reserved ranges. Driver code should preserve reserved bits unless hardware documentation explicitly permits writes.
- Several override and ASIC-input groups mirror similar signals with different bit positions; mixing `*_OVRD_IN`, `*_ASIC_IN`, `*_PCS_IN`, and `*_PMA_IN` macros would be easy.
- Most masks use `L` suffix constants and 16-bit layouts; callers should still use appropriate unsigned register types to avoid sign/width surprises in generic bit helpers.

Study notes: read this as a register map, not handwritten logic. The recurring pattern is: use `MASK` to isolate the field and `SHIFT` to position or decode the field. The most important conceptual clusters are lane analog calibration, PCS/PMA handshake overrides, RX/TX adaptation and equalization, FSM fast-calibration controls, interrupt status/masks/clears, and CR2 supervisor PLL/refclk/bandgap controls.
