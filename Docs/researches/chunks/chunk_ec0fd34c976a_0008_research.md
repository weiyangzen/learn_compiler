# Chunk Research: chunk_ec0fd34c976a_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h`  
Line range: 17354-19857

## Scope

This chunk is a generated AMD DCE 12.0 register field shift/mask header segment. It contains no functions, structs, runtime branches, or executable control flow. Its API surface is a large set of C preprocessor constants used by AMDGPU display code to pack, extract, test, and acknowledge fields in memory-mapped display controller registers.

The chunk begins inside `DCP1_GRPH_XDMA_CACHE_UNDERFLOW_DET_STATUS` and ends at the first field of `DCP2_REGAMMA_CNTLA_END_CNTL1`, so both edges are partial register definitions. The complete register definition context for the first and last registers is in adjacent chunks.

Major address blocks visible in this chunk:

- Tail of `dce_dc_dcp1_dispdec`: final DCP1 XDMA underflow/flip/surface-counter masks.
- `dce_dc_lb1_dispdec`: line-buffer 1 format, memory, vline/vblank interrupts, keyer, buffer status, urgency, and MVP swap/AFR controls.
- `dce_dc_dcfe1_dispdec`: DCFE1 clocking, soft reset, memory power control/status, misc, and flush status.
- `dce_dc_dc_perfmon4_dispdec`: perf counter and perf monitor control/state/value/interrupt masks.
- `dce_dc_dmif_pg1_dispdec`: DMIF pipe arbitration, watermark, urgency, stutter, low-power, repeater, preprocessor, and DVMM status masks.
- `dce_dc_scl1_dispdec`: scaler coefficient RAM, filter, viewport, overscan, update, conflict, and mode-change masks.
- `dce_dc_blnd1_dispdec`: blender control, stereo mode, update, underflow interrupt, v-update lock, and register-update status masks.
- `dce_dc_crtc1_dispdec`: CRTC timing, sync, triggers, counters, stereo, snapshot, interrupts, update locks, CRC, external timing sync, static screen, 3D structure, GSL, and DRR masks.
- `dce_dc_fmt1_dispdec`: formatter clamp, dynamic expansion, pixel encoding/subsampling, bit-depth/dither, CRC, stereo, and 4:2:0 hblank masks.
- Start of `dce_dc_dcp2_dispdec`: DCP2 graphics plane, surface addresses, color conversion matrices, cursor, LUT, CRC, DVMM/PTE, GSL, XDMA underflow, and regamma startup masks.

## APIs

The public interface is macro-only. Each field usually has two constants:

- `REGISTER__FIELD__SHIFT` gives the bit position used when constructing or decoding a register value.
- `REGISTER__FIELD_MASK` gives the bit mask for the field.

The macro prefixes encode display pipe or functional block instance:

- `DCP1_`, `LB1_`, `DCFE1_`, `DMIF_PG1_`, `SCL1_`, `BLND1_`, `CRTC1_`, and `FMT1_` describe pipe/block instance 1.
- `DC_PERFMON4_` describes performance monitor instance 4.
- `DCP2_` begins graphics plane/controller instance 2 near the end of the chunk.

These constants are typically consumed by register access helpers in AMD display code, such as read/modify/write helpers that combine an address macro from a companion register-address header with these shift/mask macros. This chunk itself does not define the register addresses, enum values for field meanings, or helper macros.

## Control Flow

There is no executable control flow. The logical flow is the generated register ordering:

1. Complete the tail of DCP1 XDMA underflow and flip/surface-counter status fields.
2. Define the pipe-1 display pipeline from line buffer (`LB1`) through DCFE, DMIF, scaler, blender, CRTC, and formatter.
3. Start the next graphics controller instance (`DCP2`) with plane format/addressing, color pipeline, cursor, LUT, CRC, DVMM, GSL, XDMA, and regamma fields.

Within each register comment, definitions follow a stable pattern: all `__SHIFT` constants first, then corresponding `_MASK` constants. Driver code using these macros depends on that naming convention rather than on this file having functions or call relationships.

## State

The represented hardware state is display-pipe register state, not C program state. Important state categories visible here include:

- Plane and flip state: DCP1/DCP2 surface addresses, high address bits, in-use address, pitch, DFQ controls, flip pending/taken bits, flip interrupt bits, XDMA flip and underflow status.
- Line-buffer state: LB1 memory sizing, data format, vline/vblank status and acknowledgements, urgency thresholds, empty/full conditions, outstanding request status, and MVP AFR/swap-lock fields.
- Clock/reset/power state: DCFE1 clock gate disables, soft-reset bits, memory power force/disable/mode/status fields, and flush completion bits.
- Performance monitor state: DC_PERFMON4 counter selection, run/stop modes, counter state, counted values, high/low value fragments, and counter interrupt status/ack bits.
- Memory-interface state: DMIF_PG1 arbitration slots, watermarks, urgency/stutter/P-state policy, repeater timing, and DVMM forced-flip status/clear bits.
- Scaler/blender/formatter state: SCL1 coefficient RAM selection/data/update/conflict fields, viewport and overscan fields, BLND1 alpha/stereo/update/underflow fields, and FMT1 clamp/dither/CRC/pixel-encoding/subsampling fields.
- Timing-generator state: CRTC1 totals, blank/sync windows, triggers, force-count controls, stereo/snapshot status, interrupt masks/status/clear bits, CRC windows/data, external timing sync, static-screen detection, 3D structure, GSL, and DRR control.
- Color pipeline state: DCP2 input/output CSC matrices, common matrices, gamut remap, denorm/round/clamp, degamma/regamma, prescale, display LUT, and CRC fields.

State transitions such as interrupt acknowledgement, clear bits, update locks, reset requests, and pending/taken status are only exposed as bit definitions here. Their ordering and side effects are controlled by hardware and by driver code outside this chunk.

## Dependencies

Visible dependencies are naming and hardware-contract dependencies rather than C includes:

- Companion DCE 12.0 register address headers are needed to pair these field masks with actual MMIO register offsets.
- AMDGPU display register access helpers must know the same `REGISTER__FIELD` naming convention for shifts and masks.
- Hardware documentation or generated register databases define the semantic values for multi-bit fields such as pixel formats, CSC modes, stereo modes, interrupt types, clock modes, stutter policies, and memory power states.
- Adjacent chunks in this same header define the rest of partial registers and the rest of the DCP1/DCP2 instance families.
- The Linux DRM/AMDGPU display stack depends on these constants matching the DCE 12.0 hardware layout exactly; there is no runtime validation in this header.

## Risks And Edge Cases

- The chunk starts in the middle of `DCP1_GRPH_XDMA_CACHE_UNDERFLOW_DET_STATUS`; consumers need the preceding chunk for `CNT`, `CNT_STATUS`, `FRAME_MASK`, and `FRAME_ACK` shift definitions.
- The chunk ends in the middle of `DCP2_REGAMMA_CNTLA_END_CNTL1`; the matching mask and subsequent regamma region definitions are outside this range.
- Several field names include suffixes such as `_MASK_MASK`, `_INT_MASK_MASK`, and `_MSK_MASK`. These are generated names for fields whose hardware name itself contains `MASK` or `MSK`; manual cleanup would risk breaking expected macro names.
- Most masks use `L`-suffixed constants. Call sites should preserve unsigned/width expectations when shifting or combining into 32-bit register values.
- Multi-bit fields encode hardware enums not visible here. Incorrect literal values can still fit the mask but program invalid hardware behavior.
- Interrupt/status fields commonly have separate occurred/status, clear/ack, mask, and type bits. The header does not say which bits are write-one-to-clear or read-only; driver code must follow block-specific programming sequences.
- Repeated pipe-instance patterns make copy/paste errors easy. For example, DCP2 fields mirror DCP1-style graphics fields but target instance 2; using a pipe-1 mask with a pipe-2 register address would be a silent compile-time success and a runtime bug.

## Unresolved Cross-Chunk References

- The preceding chunk contains the beginning of `DCP1_GRPH_XDMA_CACHE_UNDERFLOW_DET_STATUS` and earlier DCP1 graphics-plane fields.
- The following chunk contains the rest of `DCP2_REGAMMA_CNTLA_END_CNTL1` and later DCP2 regamma region definitions.
- Register offset macros for the registers named here are not in this chunk; they are expected in companion `*_offset.h` or related generated AMD ASIC register headers.
- Field value enumerations and programming sequences for clocks, resets, watermarks, scaling modes, CRC modes, color spaces, LUT formats, DVMM/PTE behavior, and interrupt clearing are not present.
- The higher-level AMDGPU display code that binds these masks to concrete MMIO accesses, locking, pipe selection, and update timing is outside this header segment.
