## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`

This chunk is a generated AMD GPU register bitfield mask header for DPCS 4.2.2. It defines C preprocessor constants for register field shifts and masks, mostly for `DPCSSYS_CR1` raw always-on lane blocks and supervisor blocks. The visible content is declarative only: no functions, structs, control flow, or runtime logic.

Important symbol patterns:
- Per-register field constants use:
  - `REGISTER__FIELD__SHIFT`
  - `REGISTER__FIELD_MASK`
- Most fields are 16-bit register slices, with masks such as `0x0000FFFFL`, `0x000000FFL`, or reserved high-bit masks.
- The chunk starts mid-file and mid-definition, and ends mid-definition at `DPCSSYS_CR1_SUPX_ANA_RTUNE_CTRL__RESERVED_15_8__SHIFT`, so this is only a partial view.

Visible lane groups:
- `DPCSSYS_CR1_RAWAONLANE1_DIG_*`
- `DPCSSYS_CR1_RAWAONLANE2_DIG_*`
- `DPCSSYS_CR1_RAWAONLANE3_DIG_*`
- `DPCSSYS_CR1_RAWAONLANEX_DIG_*`

These groups repeat the same register layout across lanes. They cover RX/TX adaptation, DFE tap values, slicer controls, calibration status, MPLL disable/status, signal detection, VREF generation, DCC calibration codes, firmware configuration, transceiver mode overrides, and TX DCC configuration.

Supervisor/global visible groups:
- `DPCSSYS_CR1_SUPX_DIG_*`
- `DPCSSYS_CR1_SUPX_ANA_*`

These include ID code fields, reference clock overrides, MPLLA/MPLLB divider and HDMI clock controls, MPLL override inputs, fractional-N PLL fields, spread-spectrum clocking peak/stepsize fields, charge-pump fields, supervisor override/status fields, ASIC input mirrors, bandgap control, prescaler control, and the beginning of RTUNE analog control.

Dependencies are purely preprocessor-level. The header is intended to be included by AMD DRM display/PHY code that performs MMIO register composition using these masks and shifts. It likely pairs with address-offset headers, but no such companion file is visible in this prompt.

Integration role: this file provides the ABI-facing hardware register contract used by driver code to read, mask, shift, and write specific DPCS PHY fields without hardcoding bit positions at call sites. Correctness depends on exact alignment with the ASIC register specification.

Risks:
- A wrong mask or shift can silently program the wrong hardware bit.
- Repeated lane blocks make copy/paste or generation errors hard to spot manually.
- Reserved masks are defined, but driver code should avoid writing nonzero reserved bits unless hardware documentation explicitly requires it.
- Many fields are low-width calibration or PLL controls; invalid values could affect link training, clocking, signal detection, or PHY power-up.
- The partial chunk cannot confirm include guards, generator provenance, address definitions, or whether all register names are complete.

Study notes:
- Treat this as generated hardware-description source, not hand-authored logic.
- Compare lane `1`, `2`, `3`, and `X` definitions structurally when auditing for consistency.
- Pay special attention to paired override fields: most use a value bit/field plus an enable bit, for example `*_OVRD_VAL` with `*_OVRD_EN`.
- MPLLA/MPLLB definitions are parallel; differences between `OVRD_IN_*` and `ASIC_IN_*` fields are visible and should not be assumed interchangeable.
- Masks use `L` suffix constants and are suitable for C macro arithmetic in kernel-style register helpers.
