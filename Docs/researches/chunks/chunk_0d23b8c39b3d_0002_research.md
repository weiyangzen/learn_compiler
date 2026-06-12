# Chunk Research: chunk_0d23b8c39b3d_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 2388-4748

## Scope

This chunk is a generated AMD GPU register shift/mask header slice for DPCS 4.2.3. It contains C preprocessor constants only: `#define` symbols for register field bit shifts and masks. There are no functions, structs, enums, inline helpers, includes, or executable statements in the requested range.

The slice starts in the middle of the `RDPCSTX3_RDPCSTX_CLOCK_CNTL` register group, covers the remainder of the `RDPCSTX3` transmitter field definitions, a complete mirrored `RDPCSTX4` transmitter field block, small `RDPCSPIPE0` and `RDPCSPIPE1` DPALT field blocks, broad `DCIO` and `DC_GPIO` field definitions, and ends in the `DCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED*` reserved macro block. The final visible register is `DCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED8`; `RESERVED9` and later entries continue in the next chunk.

## APIs And Data Defined

- The API surface is a collection of compile-time macros named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- `*_SHIFT` macros define the bit position of a field inside its 32-bit register value.
- `*_MASK` macros define the field mask, usually matching the shift and width. Most masks are single-bit flags, but multi-bit fields appear for lane rates, widths, PLL parameters, GPIO receive states, drive strengths, and reserved 32-bit fields.
- The `RDPCSTX3` and `RDPCSTX4` blocks expose the same register shape for two transmitter instances. Visible fields cover clock control, interrupt status/masking/clear bits, CR address/data access, SRAM power control, scratch/spare registers, PHY reset/power/loopback/lane controls, DP/HDMI PLL controls, fuse calibration values, DPALT access controls, debug/OCLA selection, byte-order controls, and PLL update override registers.
- `RDPCSPIPE0_RDPCSPIPE_PHY_CNTL6` and `RDPCSPIPE1_RDPCSPIPE_PHY_CNTL6` expose only DPALT state fields: `RDPCS_PHY_DPALT_DP4`, `RDPCS_PHY_DPALT_DISABLE`, and `RDPCS_PHY_DPALT_DISABLE_ACK`.
- The `DCIO` block defines generic clock and routing fields: generic A/B clock mux controls, DCIO clock gating/test-clock selection, reference clock output selection, UNIPHY A-E channel invert and crossbar source fields, write-command delay, pin straps, intercept state, backlight PWM frame-start display selection, GSL/genlock/swaplock pad routing, and soft resets for UNIPHY, DSYNC, and PWRSEQ blocks.
- The `DC_GPIO` and AUX/I2C-related blocks define field masks for generic GPIO pads, DDC1-DDC5, DDCVGA, genlock/swaplock, HPD1-HPD6, power sequencer output selection, pad strengths, AUX pad wake/RX selection, TX12 enable, AUX/HPD slew/spike/comparator/bias/resistance controls, receive enable, pull-up enable, AUX termination/swap/hysteresis controls, AUX control nibbles, voltage-output-drive tuning, DDC I2C mode/pad control, and AUX/I2C pad power-good status.
- The final `DCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED0` through `RESERVED8` macros expose full-register reserved fields with shift `0x0` and mask `0xFFFFFFFFL`.

## Control Flow

This chunk has no runtime control flow. Its macros are consumed by driver code and register-table macros that construct read/modify/write operations against memory-mapped hardware registers.

The typical consumer flow is:

1. Include this `*_sh_mask.h` header together with the matching DPCS offset header.
2. Use token-pasted register/field names to retrieve the field mask and shift.
3. Prepare register values by shifting field values by `*_SHIFT` and applying `*_MASK`.
4. Pass the resulting masks and values to AMD display register helpers for MMIO reads, writes, or masked updates.

Wrong constants in this chunk alter downstream control flow indirectly by making later hardware programming hit the wrong bits. The affected paths would include PHY bring-up/reset, DPALT handoff, PLL programming, lane enable/disable handshakes, GPIO/DDC/AUX pad setup, HPD detection, and display clock/reset routing.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- It describes hardware state fields for DPCS transmitter instances 3 and 4, two DPCS pipe DPALT status registers, DCIO routing/reset controls, and DC GPIO/AUX/I2C pad controls.
- `RDPCSTX*_RDPCSTX_CNTL`, `CLOCK_CNTL`, `PHY_CNTL*`, and `DPALT_CONTROL_REG` fields affect transmitter reset, clocking, FIFO behavior, lane state, PLL/divider programming, and DPALT ownership when used by consumers.
- Interrupt fields split status bits, clear bits, and mask bits in one register family. Consumers must treat fields such as `*_ERROR_CLR` and `*_ERROR_MASK` as semantically different even when names are mechanically similar.
- GPIO/DDC/HPD fields model pad muxing, direction/output-enable, input sampling, pull and drive controls, voltage/I2C mode, and AUX polarity/swap settings. These constants are used to configure physical display connector side-band behavior.
- Reserved UNIPHY macro fields intentionally expose all 32 bits as opaque state; consumers should avoid inferring subfield semantics from this header.

## Dependencies

- This header depends on the generated register naming contract used throughout AMDGPU display code: exact register names, field names, `__SHIFT` suffixes, and `_MASK` suffixes are part of the macro API.
- The matching offset/address definitions for these registers live outside this chunk, in the corresponding DPCS 4.2.3 offset header. This chunk only defines bit positions inside register values.
- Runtime use depends on AMDGPU/DC register access helpers that combine register offsets with these masks and shifts for masked MMIO updates.
- The `RDPCSTX3` block began before this chunk; line 2388 starts after several `RDPCSTX3_RDPCSTX_CLOCK_CNTL` shift macros already appeared in the previous chunk.
- The `DCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED*` block continues after this chunk, so the complete reserved-register sequence is cross-chunk.
- The register-map source/generator is not visible here; field names and bit positions should be treated as generated ASIC contract data rather than hand-maintained logic.

## Risks And Invariants

- Numeric fidelity is the key invariant. A one-bit shift or mask error can silently corrupt PHY, clock, GPIO, or AUX/DDC programming.
- `RDPCSTX3` and `RDPCSTX4` are mirrored blocks. Their field layouts should stay identical except for the instance prefix. Accidental cross-instance renaming would compile only if no token-paste consumer references the missing name, but would break per-instance register tables.
- Several fields have mechanically awkward names such as `*_MASK_MASK` because the hardware field itself is named `*_MASK`. These are not duplicate suffix mistakes; they encode mask bits for interrupt-mask fields.
- Multi-bit fields must be updated with mask-and-shift helpers, not boolean writes. Examples include PLL fraction/divider/multiplier fields, lane rate/width fields, GPIO receive fields, drive strengths, AUX controls, and reserved full-register fields.
- Some control/status pairs share similar names, such as request/acknowledge, enable/stable, disable/disable_ack, clear/status, and input/output GPIO variants. Treating them as symmetric writable bits is risky without the programming sequence from consuming code.
- The chunk boundary is not semantically aligned at the start: the `RDPCSTX3_RDPCSTX_CLOCK_CNTL` comment and first two visible shift fields are in the previous chunk.
- The chunk boundary is not semantically aligned at the end: `DCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED9` and later reserved macros are in the next chunk.
- Reserved full-register macros should not be decomposed into invented fields. They represent opaque generated register coverage.

## Unresolved Cross-Chunk References

- Previous chunk: the beginning of the `RDPCSTX3_RDPCSTX_CLOCK_CNTL` group, including its register comment and early shift definitions such as `RDPCS_EXT_REFCLK_EN` and `RDPCS_TX0_CLK_EN`.
- Previous chunk: earlier `RDPCSTX3_RDPCSTX_CNTL` definitions that establish the first control register for the same transmitter instance.
- Next chunk: `DCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED9` and the remaining `DCIO_UNIPHY1` reserved macro sequence.
- Offset/address definitions for all visible registers are outside this chunk and are required to resolve actual MMIO addresses.
- Driver call sites that consume these masks and shifts are outside this chunk, so access direction, sequencing, reset timing, and read-only versus write-only behavior cannot be proven from this slice alone.
- Hardware documentation or the generator database is required to validate why some fields are reserved, why some bit ranges have gaps, and which fields require ordered handshakes.
