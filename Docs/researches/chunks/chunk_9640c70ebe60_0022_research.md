# Chunk Research: chunk_9640c70ebe60_0022

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`
Line range: 51632-54108

## Overview

This chunk is part of a generated AMD DCN 3.0.0 register shift/mask header. It contains no functions or executable branches; its API is a set of preprocessor constants that describe bit positions and bit masks for display stream compression, display perfmon, and writeback/color-pipeline registers. Register access code elsewhere combines these `__SHIFT` and `_MASK` macros with register address macros from sibling headers to read, write, or update hardware fields.

The range starts inside `DSCC2_DSCC_PPS_CONFIG17`, containing only the final three masks for QP range 4. It then covers the tail of DSC slice/compressor instance 2, full generated blocks for DSC/DSCC instances 3 through 5 and their perfmon blocks, the writeback 0 top-level control block, writeback perfmon 27, and the beginning of the DWB color-processing block through `DWB_OGAM_RAMB_END_CNTL1_R`. The range ends before the matching `DWB_OGAM_RAMB_END_CNTL2_R` and RAMB offset/region registers.

## APIs And Register Families

- `DSCC2_*`, `DSC_TOP3/4/5_*`, `DSCCIF3/4/5_*`, and `DSCC3/4/5_*` expose display stream compression control and status fields. The visible fields include DSC top control/debug bits, DSCC interface slice dimensions and muxing, DSCC configuration/status/interrupt fields, PPS programming registers, memory power controls, squared-error counters, max-absolute-error counters, and rate buffer fullness counters.
- `DSCC*_DSCC_PPS_CONFIG*` defines DSC picture parameter set fields: version and identifier fields, line/buffer/chunk/slice dimensions, bits-per-pixel, block prediction, offset/scale parameters, delay/final-offset values, flatness and RC model settings, native 4:2:2/4:2:0 flags, and range table entries `RANGE_MIN_QP*`, `RANGE_MAX_QP*`, and `RANGE_BPG_OFFSET*`.
- `DC_PERFMON23` through `DC_PERFMON27` define performance-counter control, counted-value selection, counter state, global perfmon control, interrupt/misc flags, counter-value low, and high/low readback fields. Instances 23-26 are paired with DSC instances 2-5; instance 27 is paired with writeback 0.
- `DWB_*` top-level macros define writeback enable/clock gating, DWB memory power for output FIFO and OGAM LUT memories, frame-capture mode, crop/window/source sizes, update lock/pending state, CRC control/masks/values, output format/denorm/min/max, MMHUBBUB backpressure tracking, host-read rate control, overflow interrupt/status/counters, and soft reset.
- `DWB_HDR_MULT_COEF`, `DWB_GAMUT_REMAP*`, and `DWB_OGAM*` define writeback color-processing fields: HDR multiplier, gamut remap mode and coefficient format, two sets of packed 16-bit gamut-remap matrix coefficients, OGAM mode/select/current state, LUT index/data/control, and piecewise-linear RAM A and RAM B region metadata.
- `DWB_OGAM_RAMA_REGION_0_1` through `DWB_OGAM_RAMA_REGION_32_33` each pack two region descriptors. For each pair, the first region uses low bits for LUT offset and segment count, and the second region uses the upper half with the same 9-bit offset and 3-bit segment-count pattern.

## Control Flow

There is no local control flow in this chunk. The generated macros form data consumed by DRM display register helpers. Typical caller flow is:

1. Select a register address from the matching DCN 3.0.0 address header or a higher-level `reg` table.
2. Use a `__SHIFT` macro to align a field value and the corresponding `_MASK` macro to clear or isolate the field.
3. Read, write, or read-modify-write the hardware register through AMDGPU/DC register access helpers.

The meaningful sequencing in the header is structural rather than executable. DSC instances repeat in order: DSC top, DSCCIF, DSCC, PPS, error/rate counters, then DC perfmon. The DWB section similarly groups top-level writeback controls, perfmon controls, then DWB color-processing controls. The partial line boundaries mean this chunk cannot independently describe the complete `DSCC2_DSCC_PPS_CONFIG17` or `DWB_OGAM_RAMB` API.

## State And Data

The chunk defines compile-time constants for hardware register state. There are 2133 `#define` lines in the requested range: 1065 shift constants and 1068 mask constants. The data domains include:

- DSC compressor programming state: PPS fields, line/slice dimensions, rate-control thresholds, flatness/QP range tables, mode flags, interrupt/status bits, and compression-quality/error counters.
- Perfmon state: event selection, counted-value type, increment/run/stop/restart/interrupt modes, counter active/state bits, counter value snapshots, and interrupt ack/mask controls.
- DWB top-level state: enable and clock gating, memory power state, frame-capture/cropping parameters, update synchronization, CRC generation, overflow reporting, output clamping/formatting, backpressure counters, and soft reset.
- DWB color state: HDR multiplier, gamut remap matrix banks A/B, OGAM LUT access controls, RAM A and RAM B PWL start/end/base/slope/offset fields, and RAM A region tables.

Several bit-layout invariants are visible:

- Most field names come in exact shift/mask pairs under the same register prefix. Code generation or table consumers likely assume this naming convention.
- Full-width counters and data fields use `0xFFFFFFFFL`; packed two-field registers commonly use low 16 bits and high 16 bits.
- DSCC range-table registers pack two QP ranges per register using 5-bit min, 5-bit max, and 6-bit BPG offset fields at bit positions `0`, `5`, `10`, `16`, `21`, and `26`.
- Perfmon control fields reserve high selector bits such as `PERFCOUNTER_CNTL_SEL` and `PERFCOUNTER_CNTL2_SEL` at bits 29-31.
- DWB OGAM region-pair registers pack offsets at bits `0` and `16`, segment counts at bits `12` and `28`, leaving gaps that callers must preserve.

## Dependencies

- This header depends on the sibling generated register address header for the actual register addresses. The macros here only describe field layout, not MMIO offsets.
- AMD display code in the DCN/DM stack depends on these names through register-field tables and helper macros that use `REG_FIELD`, `REG_SET`, `REG_GET`, `REG_UPDATE`, or equivalent generated field descriptors.
- DSCC and DSC PPS users depend on DSC programming code that computes PPS values, range table entries, native 4:2:2/4:2:0 mode flags, rate-control offsets, and error/statistics reads.
- Perfmon macros depend on display perfmon setup and readback code that selects events, controls counter run modes, handles interrupts/acks, and reads high/low counter values in the correct order.
- DWB macros depend on writeback programming code for capture mode, output format, CRC/debug reads, overflow handling, MMHUBBUB backpressure diagnostics, gamut remap, and output gamma LUT programming.
- Hardware semantics are external to this generated header. The header records bit layout for DCN 3.0.0, but it does not validate field values, ordering constraints, reset values, or side effects.

## Risks

- This is hardware-facing generated data. A wrong shift or mask can silently program the wrong hardware field, corrupt DSC bitstreams, misconfigure writeback, or make perf counters report misleading data.
- The macros are untyped constants and do not validate input widths. Callers that shift/mask manually or pass over-wide values can truncate fields without diagnostics.
- Partial-register updates are risky for status and interrupt fields. Fields such as overflow ack/mask/status, DSCC interrupt control/status, and perfmon interrupt ack/status may have write-one-to-clear or read-sensitive behavior that is not expressible in this header.
- Register instance numbers are easy to confuse. `DSCC3/4/5` and `DC_PERFMON24/25/26` repeat nearly identical layouts, while `DC_PERFMON23` belongs to the tail of the prior DSC instance and `DC_PERFMON27` belongs to DWB.
- The line range cuts across generated register groups. A merger that treats this chunk as complete would miss the first half of `DSCC2_DSCC_PPS_CONFIG17` and the continuation of RAMB OGAM registers after `DWB_OGAM_RAMB_END_CNTL1_R`.
- DWB color registers contain many repeated channel-specific and region-pair names. Copy/paste errors between `R`, `G`, `B`, RAM A, and RAM B fields could produce visually subtle color errors.
- Some masks intentionally include gaps between fields. Reconstructing masks from apparent field widths instead of using the generated constants could clobber reserved bits.

## Unresolved Cross-Chunk References

- `DSCC2_DSCC_PPS_CONFIG17` begins before line 51632. This chunk only sees `RANGE_MIN_QP4_MASK`, `RANGE_MAX_QP4_MASK`, and `RANGE_BPG_OFFSET4_MASK`; the shifts and QP3 fields are in the previous chunk.
- Earlier DSCC2/DSC2/DSCCIF2 definitions and the corresponding address-block opening are outside this range. This chunk only contains the tail of instance 2 plus its perfmon 23 block.
- `DWB_OGAM_RAMB_END_CNTL2_R`, `DWB_OGAM_RAMB_OFFSET_*`, RAMB region tables, and any later DWB color-processing macros continue after line 54108.
- The actual register-address macros, reset values, access attributes, and generated register lists are not in this shift/mask header chunk.
- Driver call sites that program these fields are outside this chunk, so side-effect semantics such as interrupt clearing, update-lock timing, LUT write sequencing, and safe readback order must be confirmed in the relevant AMD display source files.
