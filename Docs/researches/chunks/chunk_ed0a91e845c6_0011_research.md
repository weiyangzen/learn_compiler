# Chunk Research: chunk_ed0a91e845c6_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h`
Line range: 24850-27342

## Scope

This chunk is a generated-style register field header segment for AMD DCE 12.0 display hardware. It exports C preprocessor constants for bit shifts and bit masks. There are no functions, structs, inline routines, branches, loops, or direct memory accesses in this slice.

The line range begins inside the `DCP4_COMM_MATRIXB_TRANS_C31_C32` register definition and ends inside the `DCP5_GRPH_FLIP_CONTROL` register definition, so both edges are partial definitions whose complete context is outside this chunk.

## API Surface

The exported API is the macro naming convention:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

These constants are intended for register programming helpers elsewhere in the AMDGPU display stack. The macros encode field positions and masks for packed 32-bit display controller registers.

Visible address blocks and major macro groups:

- `DCP4_*`: display controller pipe 4 graphics, cursor, LUT, color, CRC, DVMM, XDMA, regamma, alpha, and surface counter fields.
- `LB4_*`: line buffer 4 data format, memory, vline/vblank status, keyer color, urgency, FIFO, MVP flip, and swap-lock fields.
- `DCFE4_*`: display front-end 4 clock gating, soft reset, memory power, misc, and flush fields.
- `DC_PERFMON7_*`: performance counter and perfmon control/state/value fields.
- `DMIF_PG4_*`: display memory interface page/pipe arbitration, watermark, urgency, stutter, low-power, repeater, preprocessing, and DVMM status fields.
- `SCL4_*`: scaler coefficient RAM, mode, tap, bypass, automatic/manual controls, horizontal/vertical filter ratios and init values, viewport, overscan, update, sharpening, ALU, and conflict/status fields.
- `BLND4_*`: blender control, update lock/status, and underflow interrupt fields.
- `CRTC4_*`: timing generator fields for totals, blanking, syncs, triggers, stereo, status, interrupts, CRC windows/data, external timing sync, static screen, 3D, GSL, and DRR control.
- `FMT4_*`: formatter clamp, dynamic expansion, format control, bit-depth/dither, CRC, side-by-side stereo, and 4:2:0 hblank fields.
- `DCP5_*`: beginning of display controller pipe 5 graphics enable/control, surface address, pitch, viewport, gamma, update, and partial flip-control fields.

## Control Flow

This chunk has no software control flow. The effective flow is the hardware data path implied by the register groups:

1. `DCP4_*` defines source plane configuration, color conversion/remap, cursor, LUT/regamma, and surface update state.
2. `LB4_*`, `DCFE4_*`, and `DMIF_PG4_*` define buffering, front-end power/reset/clocking, and memory-interface behavior for pipe 4.
3. `SCL4_*` defines scaler setup and viewport transformation.
4. `BLND4_*` defines blend-stage controls and update synchronization.
5. `CRTC4_*` defines timing, trigger, interrupt, CRC, synchronization, and dynamic refresh behavior.
6. `FMT4_*` defines final output formatting, clamp, dithering, CRC, and stereo/420 output behavior.
7. `DCP5_*` starts the next pipe's DCP register field definitions.

Driver code using these macros is expected to compose register values by shifting field values with the `__SHIFT` constants and masking with the matching `_MASK` constants before register writes or reads.

## State Represented

The macros describe hardware state fields, including:

- Plane enablement, graphics format, tiling/swizzle mode, surface base addresses, pitch, source offsets, and visible extents.
- Update-pending, update-taken, lock, multiple-update-disable, immediate-flip, XDMA flip, DRR, and multiflip controls.
- Cursor enablement, format, address, size, position, hot spot, colors, stereo offsets, and cursor update locking.
- Color pipeline state: degamma/regamma modes, gamut/remap matrices, denorm/round/clamp, alpha/keying ranges, LUT indexing/data, and write masks.
- Dither and CRC state in DCP and FMT blocks.
- Line-buffer memory sizing, vline/vblank status and interrupt masks, urgency thresholds, empty/full status, and outstanding request status.
- Clock gating, soft reset, memory power control/status, flush, and miscellaneous front-end controls.
- DMIF arbitration, watermarks, urgency, stutter, low-power, repeater, preprocessing, and DVMM status.
- Scaler coefficient RAM selection/data, tap counts, ratios, initial phases, viewport, overscan, update state, sharpening, ALU, and mode-change detection.
- CRTC timing, blank/sync windows, trigger A/B controls, force-count, flow control, stereo, status counters, snapshots, update locking, test pattern, interrupts, CRC windows, external timing sync, static screen, 3D, GSL, and DRR.

## Dependencies

This file is a low-level register definition dependency. It likely pairs with the corresponding DCE 12.0 register offset header, commonly named like `dce_12_0_offset.h`, because this slice supplies field positions and masks but not register addresses.

Downstream dependencies are display driver code paths that program DCE 12.0 hardware. They rely on the generated macro names staying stable and matching the hardware register layout. Any code using helper macros such as field setters/getters depends on the one-to-one relationship between each `__SHIFT` and `_MASK` definition.

The chunk also depends on adjacent chunks for complete register definitions at both boundaries:

- The first two lines are only the mask definitions for `DCP4_COMM_MATRIXB_TRANS_C31_C32`; its register comment and shift definitions are before line 24850.
- The final lines start `DCP5_GRPH_FLIP_CONTROL` and include only shift definitions through `GRPH_SURFACE_UPDATE_PENDING_MODE`; the remaining masks and fields continue after line 27342.

## Risks

- Boundary incompleteness: extracting this range alone gives incomplete definitions for `DCP4_COMM_MATRIXB_TRANS_C31_C32` and `DCP5_GRPH_FLIP_CONTROL`.
- Generated-header fragility: these constants are hardware ABI data. A wrong bit position or mask can silently misprogram display hardware.
- Repetition risk: many blocks are pipe-indexed copies (`DCP4`, `DCP5`, `LB4`, `SCL4`, `CRTC4`, `FMT4`). Manual edits are prone to copy/paste errors where the prefix or field width differs.
- Mask/shift coupling: callers must use the matching shift and mask for the same field. Mixing similarly named fields across pipe instances can target the wrong bits.
- Status/control ambiguity: some fields represent write-control bits, some are status bits, and some are write-one-to-clear or pending/taken bits. The macro names alone do not encode full access semantics.
- Width limits: many values are narrow fields inside 32-bit registers, such as 8-bit seed/address-high fields, 10-14 bit coordinates, 16-bit color/CRC fields, and single-bit control/status fields. Callers must clamp or validate values before composition.

## Unresolved Cross-Chunk References

- Prior chunk needed for the start of `DCP4_COMM_MATRIXB_TRANS_C31_C32`.
- Prior DCP4 chunks likely define the earlier graphics surface and matrix registers for pipe 4, needed to understand the full DCP4 sequence.
- Later chunk needed for the remainder of `DCP5_GRPH_FLIP_CONTROL` and subsequent DCP5 register groups.
- Register address definitions are not in this `_sh_mask.h` chunk; address mapping must be resolved from the corresponding offset header.
- Access semantics, reset values, and sequencing constraints are not visible in this generated mask header and must be resolved from AMD display driver code or hardware documentation.
