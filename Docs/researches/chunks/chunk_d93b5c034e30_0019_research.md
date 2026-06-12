# Chunk Research: chunk_d93b5c034e30_0019

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h`
Line range: 44610-47224

## Scope and Role

This chunk is part of AMD DCE 12.0 generated register field metadata. It contains only preprocessor constants: each register field is represented by a `__SHIFT` macro and a matching `MASK` macro with a 32-bit hexadecimal bit mask.

The range begins inside the tail of the `DIG6_TMDS_CTL_BITS` register masks, then completes several `DIG6` TMDS/DIG/audio-format fields. Most of the chunk covers the full `dce_dc_dp6_dispdec` address block, large reserved UNIPHY macro-control ranges for UNIPHY0 and UNIPHY1, mirrored COMBOPHY common/TX/PLL register blocks for PHY instances 0 and 1, and ends mid-register in `DC_COMBOPHYPLLREGS1_OBSERVE1`.

## Visible APIs and Register Surfaces

- `DIG6_*` macros expose field positions for the sixth digital encoder's TMDS control, DC balancer, control-signal generator, lane enable, DIG version, and AFMT audio clock control.
- `DP6_*` macros expose the sixth DisplayPort stream/link surface: link control, pixel format, MSA colorimetry and timing, video stream enable/status, steer FIFO overflow flags, DPHY test/training/CRC controls, fast training state, secondary packet/audio controls, MST/MSE slot allocation tables, and MSE status.
- `DCIO_UNIPHY0_UNIPHY_MACRO_CNTL_RESERVED0` through `...RESERVED159` and the matching `DCIO_UNIPHY1_...RESERVED0` through `...RESERVED159` define full-width reserved 32-bit macro-control fields.
- `DC_COMBOPHYCMREGS0_*` and `DC_COMBOPHYCMREGS1_*` define common ComboPHY fields for fuse values, nominal margin/de-emphasis, lane power management, TX control, lane resets, impedance/calibration override, and RFU display registers.
- `DC_COMBOPHYTXREGS0_*` and `DC_COMBOPHYTXREGS1_*` define per-lane TX control for lanes 0-3: power state, power-gate enable, ready status, margin/de-emphasis selection, global link/PCS/PLL/boost fields, and per-lane RFU registers.
- `DC_COMBOPHYPLLREGS0_*` and the visible part of `DC_COMBOPHYPLLREGS1_*` define PLL frequency-control words, reference/VCO/fractional/SSC controls, bandwidth tuning, calibration, loop controls, regulator configuration, observe/debug fields, and DFT output for instance 0. Instance 1 is visible through the beginning of `OBSERVE1`.

## Control Flow

There is no executable control flow in this chunk. The header contributes compile-time macro constants consumed by AMDGPU display driver code elsewhere.

The effective runtime flow is external: call sites include this header, select register fields by macro name, and use the `__SHIFT`/`MASK` pairs to compose, extract, or update memory-mapped register values. Any sequencing rules for link training, video stream enable, PHY power, PLL programming, or audio/secondary packet handling are not encoded here.

## State and Data Model

- All state represented here is hardware register state, not C storage. The macros describe bit layout for 32-bit register words.
- The `__SHIFT` values identify least-significant bit positions. The corresponding masks identify the field width and location.
- Most fields are single-bit controls or status flags; wider fields include link timing, M/N counters, MSA overrides, secondary packet framing widths, MSE rate/slot tables, fuse-derived calibration values, PLL frequency-control words, and full-width RFU/reserved registers.
- UNIPHY reserved ranges use a uniform full-word `UNIPHY_MACRO_CNTL_RESERVED_MASK` of `0xFFFFFFFFL`, meaning the header exposes raw 32-bit reserved payloads without semantic subdivision.
- COMBOPHY blocks are heavily mirrored between instances 0 and 1 and across TX lanes 0-3. This implies consumers commonly use instance/lane-specific register tables generated from parallel naming patterns.
- The chunk starts and ends on partial register groups: the first visible lines are masks for `DIG6_TMDS_CTL_BITS`, and the final visible line is only the `digobs_trig_div` shift for `DC_COMBOPHYPLLREGS1_OBSERVE1`; the remaining masks for that register are in the next chunk.

## Dependencies

- This file depends on no functions, structs, or other headers inside the visible range; it is pure preprocessor data.
- Consumers depend on exact macro names matching generated register address headers and AMD display helper macros used elsewhere in the DRM AMDGPU tree.
- The `DP6_*` surface depends conceptually on DisplayPort link, DPHY, MSA, secondary-data-packet, audio, and MST/MSE semantics, but this chunk only names the bit fields.
- The COMBOPHY and UNIPHY surfaces depend on ASIC-specific PHY register programming rules that are not present in this mask header.
- Correct use depends on pairing these masks with the matching register offsets from related `dce_12_0` address/header files; this chunk does not define addresses.

## Risks and Invariants

- This is generated hardware ABI metadata. Manual edits are high risk because a single shift or mask typo can silently corrupt hardware register programming.
- Macro naming is part of the API surface. Renaming a field can break driver code even if the numeric value is unchanged.
- Shift/mask pairs must stay mathematically consistent. For example, a field shifted to bit 16 must have a mask covering the same field width at bit 16.
- Instance mirroring is an important invariant: UNIPHY0/1, COMBOPHYCMREGS0/1, COMBOPHYTXREGS0/1, and COMBOPHYPLLREGS0/1 should remain structurally parallel unless the ASIC specification intentionally differs.
- Reserved and RFU fields should not be treated as generally safe software controls. Their presence as masks only means the generated register database exposes the bits.
- Some status and acknowledge fields are adjacent to enable/mask fields, such as DP stream disable, steer FIFO overflow, DPHY fast training, MSE update, and PLL observe controls. External code must preserve documented write-one-to-clear or read-only behavior, which is not visible here.
- Several hardware-sensitive controls appear in this slice: DPHY training/scrambling/CRC, DP secondary packet/audio mute, lane resets, TX power gating, boost, PLL fractional/SSC/calibration, and regulator settings. Incorrect use can affect display link bring-up or stability.

## Unresolved Cross-Chunk References

- The `DIG6_TMDS_CTL_BITS` register begins before line 44610; this chunk only includes three of its mask macros.
- The address block that owns the initial `DIG6_*` macros begins before this chunk.
- `DC_COMBOPHYPLLREGS1_OBSERVE1` continues after line 47224 with additional shift and mask definitions, and `DC_COMBOPHYPLLREGS1_DFT_OUT` is also outside this chunk.
- Later chunks continue into `dce_dc_dcio_uniphy2_dispdec`, so this chunk does not cover all UNIPHY instances in the file.
- Register offsets, enumerated field values, access permissions, reset values, and programming sequences are not defined in this `_sh_mask` header slice; they must be resolved from neighboring generated headers, hardware docs, and driver call sites.
