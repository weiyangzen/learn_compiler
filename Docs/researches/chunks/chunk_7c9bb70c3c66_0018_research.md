# Chunk Research: chunk_7c9bb70c3c66_0018

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h`, lines 37661-39880.

## Scope

This chunk is a generated AMD DCN 3.5.1 register shift/mask header segment. It exports preprocessor constants only: each register field appears as paired `__SHIFT` and `__MASK` macros. There are no functions, structs, executable statements, or local runtime control flow in this line range.

The chunk covers the tail of `DC_PERFMON19`, DSC/DSCC instance 3, full or partial `DC_PERFMON20` and `DC_PERFMON21` groups, DWB frame capture/output-gamma controls, host VM controls, DP stream/audio/generic packet controls, DP symbol encoder 0, DP link encoder 0, DP DPHY/SYM32 controls, and the beginning of DP stream encoder 1 clock control.

## Macro API Surface

The API surface is the generated macro namespace consumed by AMD display register helper code. Each macro name follows:

`<register_name>__<field_name>__SHIFT`

`<register_name>__<field_name>_MASK`

Visible register-family groups include:

- `DC_PERFMON19_*`, `DC_PERFMON20_*`, and `DC_PERFMON21_*`: performance monitor counter control, counter state, run/stop selection, current-value low/high reads, interrupt status, interrupt ack, counter-off behavior, and read selector fields.
- `DSC_TOP3_*`, `DSCCIF3_*`, and `DSCC3_*`: DSC clock gating, DSC input-interface config, picture size, slice count, PPS fields, rate-control buffer state, overflow/underflow interrupt enables/status bits, memory power state, squared-error counters, max absolute-error counters, and fullness-level counters.
- `DWB_*` and `FC_*`: display writeback enable/clock gates, memory power control, frame capture mode/window/source dimensions, update locking/pending, CRC controls/masks/results, output format and denorm/min/max fields, MMHUBBUB backpressure counters, host read rate control, overflow status/counter, soft reset, HDR multiplier, gamut-remap coefficients, and large OGAM RAM A/B programming tables.
- `DCHVM_*`: host VM initialization request, dummy full-width control, HVM clock gate controls, memory control, and RIOMMU control/status fields.
- `DP_STREAM_ENC0_*`, `APG0_*`, `DME5_*`, and `VPG5_*`: stream encoder clock/input/audio controls, audio packet generator controls/status/CRC/memory power, DME control/memory control, VPG generic packet access/data, frame and immediate update bits for generic packets, status/conflict bits, memory power fields, ISRC data access, and MPEG info packet fields.
- `DP_SYM32_ENC0_*`: symbol encoder enable/reset/status, video FIFO control, MSA and pixel-format double buffering, MSA data words, hblank control, repeated SDP/GSP controls 0-14, SDP audio controls, metadata packet control, MSA/VBID/video stream controls, panel replay tunneling control, video CRC controls/results/status, memory power, and spare register fields.
- `DP_LINK_ENC0_*`: link encoder clock enable/status and spare full-width field.
- `DP_DPHY_SYM320_*`: DPHY enable/reset/precoder/mode/lane fields, status and pending bits, SAT update, four VC rate controls, SAT VC assignment/status registers, test-pattern configuration, PRBS seeds, square pulse width, custom test-pattern payloads, error status bits, symbol override fields, and CRC config/status/count.
- `DP_STREAM_ENC1_DP_STREAM_ENC_CLOCK_CONTROL`: the first fields of stream encoder 1 clock control are visible at the chunk end.

## Control Flow

There is no runtime control flow in this chunk. The effective control flow is compile-time substitution: callers include this header and use the constants in register read/modify/write helpers. Typical consumer behavior is expected to shift a field value by `__SHIFT`, mask it with the paired `__MASK`, and combine it into a 32-bit register value.

The ordering in the file is register-database ordering rather than procedural ordering. Several blocks are repeated per hardware instance or per indexed register lane/channel, such as perfmon instances 19-21, DSCC slice/rate-control fields, DWB OGAM RAM A/B regions, VPG generic packet bits 0-14, DP SYM32 GSP controls 0-14, and DPHY VC/SAT slots 0-3.

## State Represented

The macros describe hardware state fields, not C-owned state. Important state categories visible in this chunk include:

- Enable/reset/clock state: DSC, DWB, DCHVM, DP stream encoder, DP symbol encoder, DP link encoder, DME, VPG, APG, and DPHY enable or gate bits.
- Double-buffer state: DSCC, DSCCIF, DWB update locks/pending bits, DP symbol encoder MSA/pixel format/GSP/metadata pending bits, and VPG frame/immediate update pending bits.
- Interrupt and ack state: perfmon counter interrupts, DSCC rate-buffer overflow/underflow events, DWB overflow status/ack/mask/type bits, and packet/status conflict clear bits.
- Counter and measurement state: perfmon values, DSC error/fullness counters, DWB backpressure and overflow counters, CRC values/counts, DPHY rate/saturation counters, and packet CRC/status fields.
- Memory power state: DSCC memory power, DWB output FIFO/OGAM LUT power, VPG memory power, DME memory control, DP SYM32 encoder memory power, and DCHVM memory control.
- Packet/video configuration state: DSC PPS parameter fields, frame capture windows, gamut-remap and OGAM coefficients, VPG/APG packet data, DP MSA words, SDP/GSP scheduling, audio packet controls, metadata packet controls, VBID/MSA line numbers, video stream enable/status, and DPHY stream/VC/SAT scheduling.

## Dependencies

This header depends only on the C preprocessor and fixed-width literal values. It has no direct includes in this chunk, but its macros are meaningful only with companion generated register-address headers and AMD display helper macros that know how to read and write named registers.

Likely consumers are AMDGPU DCN display code paths that program DCN 3.5.1 hardware through register abstractions. They must pair these shift/mask constants with the matching register offset definitions from nearby generated headers; this file alone does not identify register addresses, reset values, access permissions, or semantic enumerations for field values.

## Risks

- The chunk begins and ends inside larger generated register families. Consumers or researchers must not infer that visible partial groups are complete.
- The macros are all untyped integer literals with `L` suffixes. Misuse in helper code can silently truncate or sign-extend if combined with inappropriate integer types, though the masks are intended for 32-bit register programming.
- Many repeated fields differ only by instance number or bit position. Copy/paste mistakes in consumers can select the wrong perfmon instance, generic packet index, GSP control index, VC slot, or OGAM RAM region.
- Status, pending, ack, and clear bits are mixed with configuration fields in the same generated namespace. Driver code must respect hardware write-one-to-clear, latch, or read-only semantics from hardware documentation; those semantics are not encoded here.
- Several fields define hardware synchronization surfaces, especially double-buffer pending/update bits and stream/packet line-number fields. Incorrect sequencing around these bits can cause display underruns, stale metadata, packet timing bugs, or missed state transitions.
- DPHY, DP SYM32, and stream encoder fields expose low-level link behavior, CRC, test-pattern, symbol override, and virtual-channel rate programming. Bad values can break link training, corrupt stream symbols, or hide diagnostic failures.

## Unresolved Cross-Chunk References

- The chunk starts at `DC_PERFMON19_PERFCOUNTER_STATE`; the matching `DC_PERFMON19_PERFCOUNTER_CNTL` and `DC_PERFMON19_PERFCOUNTER_CNTL2` definitions appear to be before line 37661 and are outside this report.
- `DSCC3_*` PPS and diagnostic fields are complete enough to summarize here, but semantic value meanings for DSC PPS fields are not present in this generated mask header.
- Repeated perfmon and encoder patterns imply neighboring chunks contain adjacent instances, such as earlier perfmon instances, other DSC/DWB/DP blocks, or stream encoder instances.
- The final visible group, `DP_STREAM_ENC1_DP_STREAM_ENC_CLOCK_CONTROL`, is cut off at `DP_STREAM_ENC_CLOCK_ON_SOCCLK_MASK` on line 39880. Remaining stream encoder 1 clock masks and subsequent `DP_STREAM_ENC1` fields are expected in the next chunk.
- Register addresses, reset defaults, enum value meanings, access type, and programming order are unresolved because they live in companion generated address headers, hardware specs, or consumer driver code rather than in this line range.
