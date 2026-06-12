# Chunk Research: chunk_4835ce144ad0_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_sh_mask.h`
Line range: 14899-17415

## Scope

This chunk is part of a generated AMD DCN 3.0.1 ASIC register shift/mask header. It contains C preprocessor constants only: no functions, structs, enums, runtime branches, or local storage. The exported surface is the set of `#define` symbols named as `<register>__<field>__SHIFT` and `<register>__<field>_MASK`, which downstream display driver code uses to compose and decode MMIO register values.

The chunk contains about 2,116 macro definitions. Major prefixes in this line range are `DC_PERFMON10`, `DPP_TOP1`, `CNVC_CFG1`, `CNVC_CUR1`, `DSCL1`, `CM1`, `DC_PERFMON11`, `DPP_TOP2`, and the beginning of `CNVC_CFG2`.

## APIs And Register Surfaces

The first visible lines continue `DC_PERFMON10_PERFCOUNTER_STATE` masks for counter state and state-select fields. The matching shifts and the first fields of this register are outside the chunk, so consumers must rely on the previous chunk for the complete `DC_PERFMON10_PERFCOUNTER_STATE` API.

`DC_PERFMON10` then defines performance monitor control and value registers:

- `PERFMON_CNTL` covers monitor state, report count, counter-off interrupt enable/status/ack, and counter-off boolean mode.
- `PERFMON_CNTL2` covers interrupt type, clock enable, and run-enable start/stop selectors.
- `PERFMON_CVALUE_INT_MISC`, `PERFMON_CVALUE_LOW`, `PERFMON_HI`, and `PERFMON_LOW` expose counter value, high/low readout, interrupt status bits, and per-counter ack bits.

`DPP_TOP1` defines DPP instance 1 top-level control:

- clock enable and gate-disable bits for DPP clock, DSCL clock, DISPCLK, and test clock selection.
- soft reset bits for `CNVC`, `DSCL`, `CM`, and `OBUF`.
- DPP CRC value and control fields, including CRC enable, continuous/one-shot state, source selection, stereo/interlace/pixel-format controls, cursor format selection, and CRC mask.
- host read rate control.

`CNVC_CFG1` defines color conversion and pre-processing for DPP pipe 1:

- surface pixel format and alpha plane enable.
- format expansion/conversion, alpha enable, bypass, clamp, update-pending, and channel crossbar fields.
- floating-point conversion bias/scale for RGB.
- color-keyer enable/mode, alpha/red/green/blue low/high ranges, 2-bit alpha LUT, pre-dealpha/pre-realpha, pre-degamma, coefficient format, and pre-CSC matrix coefficients for two banks (`PRE_CSC_*` and `PRE_CSC_B_*`).

`CNVC_CUR1` exposes cursor 0 controls for DPP pipe 1: enable, expansion, pixel inversion, ROM cursor, cursor mode, alpha modulation, update pending, two 24-bit cursor colors, and cursor FP scale/bias.

`DSCL1` defines scaler and line-buffer fields for pipe 1:

- coefficient RAM tap select/data, scaler mode, tap counts, 2-tap controls, manual replicate factors, horizontal/vertical scale ratios and init values for luma/chroma/bottom fields.
- black color, update pending, autocal mode/pipe selection, overscan, OTG blanking, recout start/size, MPC size.
- line-buffer data format and memory partitioning/counters.
- DSCL LUT/LB memory power force/disable/mode/status fields and OBUF control/memory power fields.

`CM1` is the largest surface in this chunk. It defines color-management registers for pipe 1:

- bypass/update pending, post-CSC mode and matrix banks, gamut remap mode and matrix banks, bias, coefficient formats, HDR multiplier, dealpha.
- gamma correction (`GAMCOR`) control, LUT index/data/control, start/end/offset settings, and region maps for RAM A and RAM B.
- blend gamma (`BLNDGAM`) control, LUT index/data/control, start/end/offset settings, and region maps for RAM A and RAM B.
- shaper control, offsets/scales, LUT index/data/write selection, RAM A/B start/end settings, and RAM A/B region maps.
- memory power control/status for gamma, blend gamma, shaper LUT, and 3D LUT RAM groups.
- 3D LUT mode, index, data, 30-bit data, read/write control, normalization factor, output offsets, and test debug index/data.

`DC_PERFMON11` repeats the performance monitor macro API for DPP pipe 1's DC performance monitor address block, including counter selection/mode/window/limit controls, high-bit limit, state selectors, monitor control, interrupt state/ack, and counter value readout.

`DPP_TOP2` begins DPP pipe 2 and mirrors the pipe 1 top-level control, soft reset, CRC, and host read fields.

`CNVC_CFG2` begins pipe 2 color-conversion configuration and mirrors the visible `CNVC_CFG1` surface through `PRE_REALPHA_EN`. The line range ends before the final visible `CNVC_CFG2_PRE_REALPHA__PRE_REALPHA_ABLND_EN_MASK` line, so this register is incomplete inside the requested chunk.

## Control Flow

There is no executable control flow in this chunk. The effective "flow" is include-time macro availability: C translation units include this header, then register helper macros or hand-written bitfield operations pair each `__SHIFT` and `_MASK` constant to set or extract hardware fields.

The file order is hardware-block order. Within each address block, each register comment is followed by all shift constants and then all mask constants. Repeated blocks use numeric suffixes (`1`, `2`, `10`, `11`) to distinguish DPP instances and perfmon instances.

## State

This chunk defines static register layout metadata, not mutable software state. The represented hardware state includes:

- performance counter control, interrupt, state, and value readout state for `DC_PERFMON10` and `DC_PERFMON11`.
- DPP clock gating, soft reset, CRC, and host-read configuration for pipes 1 and 2.
- CNVC pixel format, alpha, pre-CSC, color-keying, degamma, dealpha, and realpha configuration for pipes 1 and 2.
- scaler geometry, filtering, line-buffer, overscan, and memory power state for `DSCL1`.
- color-management matrices, LUTs, RAM bank selectors, power state, 3D LUT state, and debug selectors for `CM1`.

Several fields are status or pending bits (`*_UPDATE_PENDING`, `*_MODE_CURRENT`, `*_MEM_PWR_STATUS`, perf counter interrupt status). These are still only bit definitions here; their synchronization semantics depend on the driver code that reads or writes the corresponding registers.

## Dependencies

This header depends on the matching register-address header and on downstream AMD display driver register access helpers. The shift/mask macros are meaningful only when paired with the corresponding register offsets from related `dcn_3_0_1` ASIC headers.

The numeric values also depend on AMD's generated DCN 3.0.1 hardware specification. The repeated pipe suffixes imply cross-file coupling with register list macros, resource tables, and code that assumes each DPP/CNVC/DSCL/CM instance has a consistent per-pipe layout.

## Risks

- A bad mask or shift silently corrupts MMIO programming. There is no type checking because the public API is raw preprocessor constants.
- The chunk starts mid-register for `DC_PERFMON10_PERFCOUNTER_STATE`; validating this register requires the previous chunk.
- The chunk ends mid-register for `CNVC_CFG2_PRE_REALPHA`; the `PRE_REALPHA_ABLND_EN_MASK` line is outside the requested range at line 17416.
- Many pipe 1 and pipe 2 definitions are intended to mirror each other. Any generated mismatch may only surface as display corruption, CRC mismatch, color pipeline errors, or power-management faults on a specific pipe.
- Large groups of repetitive LUT region definitions are prone to off-by-one errors in generated names, offsets, or masks. Consumers may program 34-region PWL tables, so an error in a single region macro can affect gamma, blend gamma, or shaper table programming.
- Memory power force/disable/status bits are hardware-sensitive. Incorrect use of these constants in runtime code could disable LUT/LB/OBUF/3D LUT memories while active.

## Unresolved Cross-Chunk References

- Previous chunk: complete `DC_PERFMON10_PERFCOUNTER_STATE` shifts and masks before line 14899 are needed to document the full perfcounter state register.
- Previous file sections: include guards, file provenance, address macros, and earlier DPP/perfmon instances are outside this chunk.
- Next chunk: `CNVC_CFG2_PRE_REALPHA__PRE_REALPHA_ABLND_EN_MASK`, `CNVC_CUR2`, `DSCL2`, `CM2`, and later pipe 2 surfaces continue after line 17415.
- Downstream driver usage is not visible here. The actual call sites that combine these masks with register writes, polling loops, interrupts, or LUT programming are in other AMD DCN source files.
