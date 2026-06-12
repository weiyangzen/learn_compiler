# Chunk Research: chunk_cac34aef98ca_0021

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_sh_mask.h`
Line range: 49540-51950

## Scope

This chunk is a generated AMD DCN 3.1.6 ASIC register shift/mask header slice. It contains C preprocessor constants only: `#define` macros for register-field shifts and masks. There are no functions, structs, enums, storage objects, include directives, conditionals, or executable statements in the requested range.

The chunk begins in the middle of `DSCC2_DSCC_PPS_CONFIG20`, covers the tail of the DSC compressor 2 register field definitions, then moves through DSCCIF2, DSC_TOP2, DC perfmon blocks, HPO top and stream mapping blocks, HDMI/DP audio/video packet-generation blocks, HPO DP stream encoders 0 and 1, and DP SYM32 encoder 0 plus part of encoder 1. It ends mid-register at `DP_SYM32_ENC1_DP_SYM32_ENC_SDP_GSP_CONTROL13__GSP_PAYLOAD_SIZE__SHIFT`; the remaining fields for that register continue after this chunk.

## APIs And Data Defined

The public API exported by this chunk is a set of long-form preprocessor macro names consumed by AMD display driver register helpers. The standard pattern is:

- `<REGISTER>__<FIELD>__SHIFT` for the bit offset within a 32-bit register.
- `<REGISTER>__<FIELD>_MASK` for the field mask, usually expressed as a hex literal with an `L` suffix.

The register families visible in this line range are:

- `DSCC2_`: DSC compressor 2 PPS range configuration tail, memory power controls, component error counters, rate-buffer fullness counters, and debug-bus rotation.
- `DSCCIF2_`: DSC compressor input-interface configuration, including underflow recovery/status, pixel format, bits-per-component, double-buffer pending state, and picture dimensions.
- `DSC_TOP2_`: DSC top-level clock gate/control and debug-control fields.
- `DC_PERFMON21_` and `DC_PERFMON22_`: performance-counter control, counter-state, monitor-control, counter-value, high, and low register fields for DSC and HPO perfmon blocks.
- `HPO_TOP_`: HPO clock-control and hardware-control fields.
- `DP_STREAM_MAPPER_`: four stream mapper control registers, each exposing a single stream-to-entity mapping field.
- `AFMT5_`: HDMI AFMT audio/video packet and IEC 60958 field definitions for the HPO HDMI stream encoder 0 AFMT block.
- `DME5_`, `DME6_`, and `DME7_`: display metadata engine control and memory-control fields for HDMI stream encoder 0 and DP stream encoders 0/1.
- `VPG5_`, `VPG6_`, and `VPG7_`: video packet generator generic packet access/data, GSP frame/immediate update controls, status, memory power, ISRC data, and MPEG info fields.
- `DP_STREAM_ENC0_` and `DP_STREAM_ENC1_`: HPO DP stream encoder clocking, input mux, audio enable, clock-ramp FIFO status/control, and spare fields.
- `APG0_` and `APG1_`: audio packet generator control, debug, packet, audio CRC, status, memory power, and spare fields for DP stream encoders 0 and 1.
- `DP_SYM32_ENC0_`: full visible DP SYM32 encoder 0 control set, including video FIFO, MSA double-buffering, pixel-format, MSA payload registers, HBLANK, generic SDP/GSP controls 0-14, audio SDP controls, metadata packet controls, video stream/VBID/panel replay/CRC controls, memory power, and spare fields.
- `DP_SYM32_ENC1_`: beginning of DP SYM32 encoder 1, from top-level control through MSA/pixel-format fields and GSP controls 0-13, ending before `GSP_CONTROL13` is complete.

## Register Groups

The DSC/DSCC portion at lines 49540-49682 provides field definitions for DSC compressor instance 2. It finishes PPS range entries for quantization parameter ranges 9-10, defines complete ranges 11-14, then exposes memory-power force/disable/state fields, 64-bit-style lower/upper squared-error components for R/Y, G/Cb, and B/Cr, max absolute error components, rate-buffer and rate-control-buffer maximum fullness counters, debug-bus rotate fields, DSCCIF input status/configuration, and DSC top-level clock/debug controls.

The `DC_PERFMON21_` and `DC_PERFMON22_` blocks define the same perf-counter schema for two hardware blocks. Their fields cover event selection, counted-value selection/type, increment/run/stop/restart/interrupt modes, active/off-mask state, counter state selection for counters 0-7, perfmon enable/clear/state, value selectors, overflow/underflow interrupt masks and acknowledgements, and low/high counter payload registers.

The HPO top and mapper blocks expose clock state/control fields such as functional clock enable, dynamic/soft clock gating, clock-domain disconnect, and PHY link-rate clock enable/status fields. The stream mapper controls provide four independently-addressed stream mapping fields.

The `AFMT5_` block is the HDMI audio formatter surface for HPO HDMI stream encoder 0. It covers VBI/audio packet control, audio infoframe words, IEC 60958 channel-status fields, audio CRC control/result, ramp generation controls, formatter status, audio layout/sample-send controls, infoframe update control, audio source selection, and AFMT memory power state.

The `DME*` and `VPG*` blocks provide packet and metadata programming surfaces. `DME5/6/7` define clock enable, CRC, metadata line-reference/enable, generic-subpacket enable, output MUX, and memory power fields. `VPG5/6/7` define generic-packet indirect access and payload bytes, 30 per-packet frame-update bits, 30 per-packet immediate-update bits, generic packet status/availability flags, memory power control/state, ISRC access/data, and MPEG infoframe bytes.

The DP stream encoder and APG blocks expose HPO DP stream encoder runtime control. `DP_STREAM_ENC0/1` define DP stream encoder clock enable/gating, input stream mux selection, audio enable, and clock-ramp FIFO status/force/reset/clear/max-threshold fields. `APG0/1` define APG enable, audio-system stall control, double-buffer pending/enable, debug generator control, packet control, CRC source/channel/result controls, audio-enabled/status flags, memory power, and spare bits.

The `DP_SYM32_ENC0_` block is complete within this range. It defines encoder clock enable, reset, valid-symbol override, video FIFO reset/status, MSA and pixel-format double-buffering, pixel encoding/colorimetry/depth/dynamic-range fields, MSA payload registers 0-8, HBLANK symbol width, GSP controls 0-14, SDP/audio/metadata controls, MSA/VBID/stream/panel-replay controls, video CRC controls/results/status, encoder memory power, and spare bits.

The `DP_SYM32_ENC1_` block begins at line 51581 and mirrors the early `DP_SYM32_ENC0_` layout through `SDP_GSP_CONTROL12`, then starts `SDP_GSP_CONTROL13`. The chunk includes only the first six shift definitions for control 13: video continuous transmission enable, idle continuous transmission enable, one-shot send, one-shot position, double-buffer enable, and payload size.

## Control Flow

There is no local runtime control flow. The only ordering is the generated declaration order:

1. Finish a register definition that began in the previous chunk.
2. Emit per-register comments and matching shift/mask macros for each hardware register field.
3. Move sequentially through address blocks for DSC, HPO, HDMI AFMT/DME/VPG, DP stream encoders, APG blocks, and DP SYM32 encoders.
4. End in the middle of a DP SYM32 encoder 1 GSP-control register.

The implied runtime flow is outside this header. Driver code includes this file, selects an MMIO/indexed register using address macros from sibling generated headers, and uses these shift/mask constants through register helper macros or manual bit operations to compose writes and decode reads.

## State And Data Effects

This chunk owns no software state and performs no writes by itself. It represents hardware register layout state for 32-bit DCN 3.1.6 display blocks.

The hardware state represented includes:

- DSC compressor state: PPS rate-control range parameters, DSC memory power settings, component error accumulators, maximum absolute error values, rate-buffer fullness counters, and DSCC debug-bus rotation.
- DSC input/top state: input pixel format, bits-per-component, underflow recovery/status, picture width/height, DSC clock enable/gating, and debug mux selection.
- Perfmon state: event selection, run/restart/interrupt modes, counted value selection, counter state, overflow/underflow status, and high/low counter values.
- HPO and stream-mapping state: clock enable/gating/status fields and stream mapper entity selection.
- HDMI/DP packet state: AFMT audio packet/infoframe/channel-status fields, DME metadata enable/mux fields, VPG generic packet payload/update/status bits, ISRC data, and MPEG infoframe payload bytes.
- DP audio state: APG enable/double-buffer/CRC/status/memory power fields and DP stream encoder audio enable.
- DP SYM32 video/link state: encoder reset/clock enable, FIFO status, MSA and pixel-format double-buffering, video stream attributes, GSP/SDP scheduling, audio and metadata packet generation, VBID/panel replay controls, CRC controls/results, and memory power state.

## Dependencies

This file depends only on C preprocessor inclusion in this range, but its names are meaningful only with the surrounding AMD generated register ecosystem:

- Sibling DCN 3.1.6 address/offset headers define the actual register addresses or indexed register IDs corresponding to these shift/mask macros.
- AMDGPU/DC display register helpers combine address, mask, and shift definitions for read/modify/write operations.
- Higher-level display, DSC, HPO, HDMI, DP, audio, packet-generation, and diagnostics code decides legal values and sequencing for these fields.
- The hardware register database or generator that produced `dcn_3_1_6_sh_mask.h` is the authoritative source for validating individual bit positions.

No local type definitions or helper macros are declared here; consumers must provide all field-packing/unpacking logic elsewhere.

## Risks And Invariants

- The range starts inside `DSCC2_DSCC_PPS_CONFIG20`; the first five shift definitions for that register are above this chunk. Treating the visible seven lines as the complete register would omit context for range QP9/QP10 layout.
- The range ends inside `DP_SYM32_ENC1_DP_SYM32_ENC_SDP_GSP_CONTROL13`; masks and the remaining shifts for SOF reference, deadline missed, pending state, double-buffer pending, and transmission line number are below this chunk.
- The file is a generated hardware ABI. Any incorrect shift/mask can silently program the wrong bit, decode a status bit incorrectly, or clobber reserved fields during read/modify/write.
- Large repeated families differ mainly by instance number, for example `VPG5/6/7`, `DME5/6/7`, `APG0/1`, `DP_STREAM_ENC0/1`, and `DP_SYM32_ENC0/1`. Copy or generation drift is difficult to catch by compilation because all names remain syntactically valid.
- Many masks use high bits or full-register masks such as `0x80000000L`, `0xE0000000L`, `0xFFFF0000L`, and `0xFFFFFFFFL`. Consumers should use the established unsigned register helper types to avoid sign or width surprises around `long` literals.
- These macros define bit positions only, not enumerated value meanings or legal sequencing. Correct programming still depends on external code knowing valid encodings for pixel formats, color depth, audio layouts, packet scheduling, clock-gating controls, and power-state fields.
- Several status-looking fields share registers with write-control fields. Callers must preserve reserved/status bits according to the hardware programming guide rather than blindly writing composed constants.

## Unresolved Cross-Chunk References

- Lines before 49540 contain the beginning of `DSCC2_DSCC_PPS_CONFIG20`, including `RANGE_MIN_QP9`, `RANGE_MAX_QP9`, `RANGE_BPG_OFFSET9`, `RANGE_MIN_QP10`, and `RANGE_MAX_QP10` shift definitions.
- Lines after 51950 contain the rest of `DP_SYM32_ENC1_DP_SYM32_ENC_SDP_GSP_CONTROL13`, subsequent `DP_SYM32_ENC1_` GSP/audio/metadata/video-control fields, and any later file epilogue.
- Earlier chunks likely contain the prior DSC compressor 2 PPS configuration registers and earlier DCN 3.1.6 register blocks for this header.
- Address/offset definitions matching these shift/mask names are not visible in this slice and must be correlated from sibling generated register headers during final synthesis.
- Driver call sites that consume these macros, plus helper macros for packing and extracting fields, are outside the requested range.
