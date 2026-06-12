# Chunk Research: chunk_720f37fc029e_0018

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`  
Line range: 42230-44691

## Scope And Purpose

This chunk is part of a generated AMD DCN 3.2 register shift/mask header. It does not define executable functions, structs, or runtime control flow. Its public surface is a dense set of preprocessor constants naming register fields, with each field represented by a `__SHIFT` bit offset and a `_MASK` bit mask.

The visible chunk covers the end of the DSC0 DSCC field set, full or partial DSC1/DSC2/DSC3 mask sets, HPO top controls, stream mapper controls, HDMI AFMT/DME/VPG packet and audio controls, DP stream/APG/DME/VPG controls, and the beginning of DP SYM32 encoder SDP generic stream packet controls.

## APIs And Exports

All APIs in this slice are C preprocessor macros. Consumers include generated register accessor tables and DRM DCN code that composes register values by shifting field values and applying masks.

Visible macro families include:

- `DSCC0_*`: continuation of DSC compressor 0 definitions, including `DSCC0_DSCC_PPS_CONFIG22`, DSCC memory power, squared/max absolute error counters, rate buffer fullness counters, and test debug bus rotation fields.
- `DSCCIF0_*` and `DSC_TOP0_*`: DSC0 input interface and top-level clock/debug fields.
- `DSCC1_*`, `DSCCIF1_*`, `DSC_TOP1_*`: DSC1 compressor configuration, status, interrupts, PPS configuration 0-22, memory power, error counters, fullness counters, input interface dimensions/format, and top clock gating.
- `DSCC2_*`, `DSCCIF2_*`, `DSC_TOP2_*`: same pattern for DSC2.
- `DSCC3_*`, `DSCCIF3_*`, `DSC_TOP3_*`: same pattern for DSC3, with its DSCC block starting inside this chunk and completing before the HPO blocks.
- `HPO_TOP_*`: HPO clock gate selection and top-level IO enable.
- `DP_STREAM_MAPPER_CONTROL0` through `CONTROL3`: stream-to-link target fields.
- `AFMT5_*`: HDMI audio formatter packet, infoframe, IEC-60958 channel status, CRC, ramp/test, status, interrupt, source control, and memory power fields.
- `DME5_*`, `VPG5_*`: HDMI stream encoder data mux and video packet generator control/memory/status fields.
- `DP_STREAM_ENC0_*`, `APG0_*`, `DME6_*`, `VPG6_*`: DP stream encoder clock/input/audio/FIFO controls, audio packet generator controls/status/CRC/memory, DP DME controls, and DP VPG generic packet/GSP/ISRC/MPEG/memory fields.
- `DP_SYM32_ENC0_*`: DP symbol encoder control, video FIFO/double-buffer/pixel format/MSA/hblank fields, plus `SDP_GSP_CONTROL0` through the first fields of `SDP_GSP_CONTROL14`.

## Register Semantics By Block

The DSC/DSCC register fields encode Display Stream Compression state. The repeated `DSCCn_DSCC_CONFIG*` fields describe slice layout, ICH behavior, rate-control model size, and disable flags. `DSCCn_DSCC_INTERRUPT_CONTROL_STATUS` combines rate buffer overflow/underflow status bits, rate control model overflow bits, end-of-frame-not-reached status, and matching interrupt enable bits in the upper half. `DSCCn_DSCC_PPS_CONFIG0-22` maps the DSC Picture Parameter Set: version, PPS identifier, line buffer depth, bits per component/pixel, chunk size, picture/slice dimensions, initial delays, scale intervals, BPG offsets, rate-control thresholds, flatness QP limits, edge factors, quant increment limits, target offsets, and range min/max QP plus BPG offsets.

The `DSCCn_DSCC_MEM_POWER_CONTROL` fields expose default low-power state, force/disable controls, and current power state for normal and native-422 memory. Error and fullness registers expose 32-bit squared error halves, 16-bit max absolute error channels, and 18-bit rate-buffer fullness counters.

The `DSCCIFn_DSCCIF_CONFIG0/1` fields describe input interface underflow recovery/status/interrupt enable, input pixel format, bits per component, double-buffer pending status, and picture width/height. `DSC_TOPn_DSC_TOP_CONTROL` fields gate or force DSC clocks; DSC0 additionally shows repeated debug-control macro definitions for `DSC_DBG_EN` and `DSC_TEST_CLOCK_MUX_SEL`.

The HPO block contains clock gate controls across display, SoC, HDMI stream/char clocks, DP stream clocks, symbol encoder clocks, and a test clock selector. It also has `HPO_IO_EN`.

The HDMI AFMT/DME/VPG sections expose audio-packet layout/channel selection, audio infoframe metadata, IEC-60958 channel status bits, CRC controls/results, ramp generator controls, status/ack bits, infoframe controls, memory power controls, DME enable/selection/memory controls, VPG generic packet access/data, GSP frame/immediate update controls, generic packet status, ISRC and MPEG packet data, and memory power state.

The DP stream encoder/APG/DME/VPG sections mirror DP output handling: stream encoder clock gating, input mux, audio enable, ramp-adjuster FIFO thresholds/status/ack controls, APG audio and packet controls, CRC, status, memory power, DME controls, and VPG generic packet/GSP/ISRC/MPEG controls. The DP SYM32 encoder fields define core encoder enable/mode, video FIFO behavior, double-buffer controls for MSA and pixel format, MSA payload fields, hblank control, and repeated SDP GSP control slots.

## Control Flow

There is no runtime control flow in this chunk. The apparent order is generated register layout order by address block and instance. Downstream code is expected to select matching `__SHIFT` and `_MASK` constants when reading, writing, or updating register fields through MMIO helper macros.

The only "flow" encoded by this data is hardware sequencing implied by field names: status/interrupt bits pair with interrupt enables; double-buffer pending bits pair with update controls; GSP one-shot trigger bits pair with transmission pending/deadline-missed/double-buffer-pending status bits; memory power force/disable fields pair with power-state readback fields.

## State Model

The state represented here is hardware register state, not C state. Main state categories visible in this chunk are:

- DSC compressor configuration and PPS state for instances 0-3.
- DSC runtime status and error accumulation, including overflow/underflow/end-of-frame status.
- DSC memory low-power state and debug/test bus state.
- HPO top-level clock and IO enable state.
- HDMI and DP packet generator state, including generic packet access, payload data, frame/immediate update behavior, ISRC/MPEG packet payload, and memory power.
- HDMI and DP audio state, including audio enable, channel/layout metadata, IEC-60958 status bits, CRC generation/results, audio FIFO status, APG status, and ramp generator values.
- DP stream and symbol encoder state, including clock/input muxing, FIFO thresholds, MSA/pixel-format double buffering, and SDP GSP transmission status.

## Dependencies And Consumers

This header depends only on the C preprocessor and fixed-width integer literal interpretation by the C compiler. It is not self-contained behavior; it must be included alongside address-definition headers and register helper macros that know how to combine `*_MASK` and `*__SHIFT` constants.

Expected consumers are AMDGPU DCN display code paths under `drivers/gpu/drm/amd/display/`, especially generated register tables and macros that use names from `dcn_3_2_0_sh_mask.h` to program DSC, HPO, HDMI, DP stream encoder, APG/DME/VPG, and DP SYM32 blocks.

## Risks And Edge Cases

- This file is generated-style data. Manual edits are high risk because a one-bit error in a mask or shift silently changes hardware programming.
- The chunk starts mid-register at `DSCC0_DSCC_PPS_CONFIG22`; its earlier fields in this register are outside the chunk, so any validation of the complete DSC0 PPS register needs the previous chunk.
- The chunk ends mid-register at `DP_SYM32_ENC0_DP_SYM32_ENC_SDP_GSP_CONTROL14__GSP_PAYLOAD_SIZE_MASK`; remaining fields for control 14 are outside the chunk.
- `DSC_TOP0_DSC_DEBUG_CONTROL` appears repeated three times around lines 42345-42358 with overlapping macro names. Because the repeated definitions have the same visible values for the repeated fields, this is likely generated duplication, but duplicate macro definitions can trigger warnings if values ever diverge.
- Repeated DSC instance blocks are structurally similar. Copy-generation drift between instances would be difficult to spot manually; comparing equivalent `DSCC1`, `DSCC2`, and `DSCC3` masks is necessary when diagnosing per-instance behavior.
- Status/control registers mix writeable control bits, interrupt enables, sticky status bits, and acknowledge bits. Consumers must use the intended register access pattern from the hardware spec; the masks alone do not distinguish write-one-to-clear from ordinary write fields.
- Several fields occupy high bits with masks such as `0x80000000L` or `0xFFFF0000L`. Code that treats these literals as signed `long` on unusual ABIs could be sensitive, although Linux DRM builds typically handle these generated constants consistently.

## Unresolved Cross-Chunk References

- Previous chunk context is needed for the beginning of `DSCC0_DSCC_PPS_CONFIG22` and earlier DSC0 PPS configuration fields.
- Later chunk context is needed to complete `DP_SYM32_ENC0_DP_SYM32_ENC_SDP_GSP_CONTROL14` and to see whether subsequent GSP control slots continue with the same field pattern.
- Address offset definitions are not in this slice; this chunk only provides field shifts and masks. Full register access requires the companion register-offset header or same-file sections outside this line range.
- Generated include guards, file-level comments, and any global aliases or aggregate macro tables are outside this slice.
