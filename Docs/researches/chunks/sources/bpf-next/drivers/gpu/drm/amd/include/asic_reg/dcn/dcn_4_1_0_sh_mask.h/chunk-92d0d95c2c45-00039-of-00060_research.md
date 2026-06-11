## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`

This chunk is a generated-style AMD DCN 4.1.0 register bitfield header. It defines `#define` constants for register field shifts and masks, mostly 16-bit fields, for DisplayPort/PHY-related `DPCSSYS_CR1_RAWLANE*` blocks. The visible range covers `RAWLANE0`, `RAWLANE1`, and begins `RAWLANE2`; the chunk starts and ends mid-file.

Important symbol patterns:

- Each register block has paired `__FIELD__SHIFT` and `__FIELD_MASK` macros.
- Common lane groups include:
  - `DIG_PCS_XF_*`: PCS cross-interface TX/RX controls, overrides, status, adaptation, equalization, lane number, ATE controls.
  - `DIG_FSM_*`: internal finite-state-machine override/status/fast calibration controls.
  - `DIG_IRQ_CTL_*`: RX/TX interrupt status, clear, and mask fields.
  - `DIG_PMA_XF_*`: PMA cross-interface lane, TX/RX, MPLL, RTUNE, MPHY, and adaptation override fields.
  - `DIG_TX_CTL_*` / `DIG_RX_CTL_*`: TX/RX FSM, clock, LOS masking, data-enable override, continuous adaptation status, and OCLA fields.
- Lane definitions are duplicated with prefix changes, e.g. `DPCSSYS_CR1_RAWLANE0_...`, `RAWLANE1_...`, `RAWLANE2_...`, preserving mostly identical bit layouts.

Dependencies are purely preprocessor-level: consumers include this header to access named shift/mask constants when composing or decoding MMIO register values. No functions, types, includes, or runtime logic are visible in this chunk.

Integration role: this file is part of AMDGPU DRM ASIC register metadata. Driver code likely combines these masks/shifts with register address headers and MMIO helpers to configure DCN PHY/PCS lane behavior, power state transitions, MPLL selection, RX/TX adaptation, DCC calibration, test overrides, and interrupt handling.

Risks and caveats:

- These constants must exactly match hardware documentation; a one-bit error can corrupt PHY programming.
- Many fields are reserved. Driver code should avoid writing reserved bits except through documented reset/default-preserving paths.
- Repeated per-lane macro blocks are prone to mechanical copy/paste or generator errors; lane prefixes may be the only difference.
- The visible chunk is partial, so include guards, provenance comments, register address definitions, and later `RAWLANE2` completion are not visible.
- Masks use `L` suffix constants; call sites should use compatible integer widths and avoid sign/shift surprises.

Study notes:

- Read register names structurally: `DPCSSYS_CR1_RAWLANE<N>_<subblock>_<register>__<field>_(SHIFT|MASK)`.
- For field extraction, use `(value & FIELD_MASK) >> FIELD_SHIFT`; for writes, shift the value and mask it.
- `OVRD_VAL` plus `OVRD_EN` pairs indicate override value and enable bits.
- `IRQ`, `IRQ_CLR`, and `IRQ_MASK` macros form the interrupt status/acknowledge/masking surface.
- `ATE_*` fields are test-oriented overrides and should be treated differently from normal runtime link-training controls.
