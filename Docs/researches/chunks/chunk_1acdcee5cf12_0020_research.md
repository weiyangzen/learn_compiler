# Chunk Research: chunk_1acdcee5cf12_0020

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`
Line range: 47072-49514

## Scope

This chunk is a generated AMD DCN 3.6 register shift/mask header slice. It contains only C preprocessor constants for hardware register fields, following the generated `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` naming convention. There are no functions, structs, enums, includes, storage definitions, or executable statements in this range.

The visible range contains 2,145 `#define` statements: 1,072 shift constants and 1,073 mask constants. The imbalance comes from chunk boundaries. The range starts inside `DSCC1_DSCC_MEM_POWER_CONTROL`, after two earlier shift definitions, and ends at the first shift definition for `HDMI_TB_ENC_ENCRYPTION_CONTROL`.

The chunk covers the tail of DSC instance 1, complete DSC instances 2 and 3, HPO top and mapper controls, HPO HDMI link/FRL/stream/audio/video packet generator blocks, DME5, VPG5, and most of the HDMI TMDS/transport block encoder register fields up to the beginning of encryption control.

## APIs And Exports

The exported API surface is the macro namespace in this generated header. Driver code combines these masks and shifts with companion register-address macros from `dcn_3_6_0_offset.h` and AMD display register helper macros to compose, update, and decode 32-bit MMIO register values.

Important register-field groups visible in this chunk:

- `DSCC1_*` tail fields define memory power control, squared-error counters, maximum absolute-error counters, rate-buffer maximum fullness readbacks, rate-control buffer fullness readbacks, and debug-bus rotate fields for DSC compressor instance 1.
- `DSCCIF1_*` and `DSC_TOP1_*` expose DSC1 input interface configuration, picture width/height, top-level clock/gating controls, and debug clock selection.
- `DC_PERFMON20_*` defines DSC1 perfmon control fields: event selection, counted-value type, hardware stop/control selection, per-counter state, perfmon state, count-off controls, interrupt enable/status/ack, current value, and high/low counter readback.
- `DSCC2_*` and `DSCC3_*` are full repeated compressor blocks for DSC instances 2 and 3. They include `CONFIG0/1`, `STATUS`, `INTERRUPT_CONTROL_STATUS`, `PPS_CONFIG0` through `PPS_CONFIG22`, memory power, error statistics, rate-buffer fullness, rate-control fullness, and debug-bus rotate fields.
- `DSCCIF2/3_*`, `DSC_TOP2/3_*`, and `DC_PERFMON21/22_*` mirror the input interface, top control/debug, and perfmon surfaces for DSC instances 2 and 3.
- `HPO_TOP_*` defines HPO clock controls for stream encoder clocks, APG clocks, HPO-DP stream clocks, ODM clocks, memory power control, clock gating, and hardware control.
- `DP_STREAM_MAPPER_CONTROL0` through `CONTROL3` provide stream-source selection fields for four HPO DP stream mapper outputs.
- `DC_PERFMON23_*` defines perfmon fields associated with the HPO top address block, using the same counter-control/state/value API shape as the DSC perfmon blocks.
- `HDMI_LINK_ENC_*`, `HDMI_FRL_ENC_*`, and `HDMI_STREAM_ENC_*` define HPO HDMI link encoder control/reset/clock fields, FRL encoder config/status/memory control fields, and HDMI stream encoder clock, mux, and clock-ramp FIFO status fields.
- `AFMT5_*` exposes HDMI audio formatter controls, including ACP/VBI/audio packet controls, audio infoframe payload fields, IEC 60958 channel-status words, audio CRC controls/results, ramp controls, status, source selection, infoframe control, and memory power fields.
- `DME5_*` defines data-mapper enable/reset/status, metadata mode, source selection, and memory power controls.
- `VPG5_*` defines video packet generator packet access/data fields, frame-update and immediate-update control bits for generic packets 0-14, generic status, memory power, ISRC access/data fields, and MPEG infoframe payload fields.
- `HDMI_TB_ENC_*` defines TMDS/transport block encoder control, pixel format, packet/ACR/VBI/GC controls, generic packet send/continue/line/immediate controls, double-buffer status, ACR N/CTS fields, buffer and memory controls, metadata packet control, active/blank timing, CRC control/result, and the first encryption-control shift field.

## Control Flow

There is no executable control flow in this chunk. The only order is generated declaration order: address-block comments group register families, and each register lists shift constants before mask constants.

The field names imply external programming flows implemented elsewhere:

1. DSC setup code enables top clocks, programs DSCCIF picture/interface parameters, loads DSCC PPS fields and rate-control thresholds, monitors double-buffer update status, and handles DSCC overflow/underflow interrupts.
2. Perfmon users select events and counter modes, arm counters, observe active/state bits, read high/low values, and acknowledge counter interrupts.
3. HPO bring-up code controls top-level HPO clocks, maps pixel streams, and configures HDMI link, FRL, and stream encoder clock/FIFO behavior.
4. HDMI audio and metadata paths program AFMT5, DME5, VPG5, and HDMI_TB_ENC packet controls to emit audio packets, generic packets, infoframes, metadata, ISRC, MPEG, and ACR packets at selected lines or immediately.
5. Diagnostics read CRC/error/status fields such as DSC error counters, FIFO error/status bits, HDMI CRC results, AFMT audio CRC results, and VPG generic status.

Runtime ordering, locking, polling delays, double-buffer commit timing, interrupt handling, and read/modify/write policy are not encoded in this header.

## State And Data Semantics

The macros do not allocate or mutate C state. They describe bit positions in hardware-visible 32-bit registers.

State represented by the fields includes:

- DSC compressor configuration and status: slice geometry, PPS protocol fields, rate-control model fields, memory low-power state, overflow/underflow latched status, interrupt enables/acks, and diagnostic error counters.
- Repeated per-instance state: DSC instances 1-3, perfmon instances 20-23, and packet generators for generic packet slots 0-14. The instance number is part of the macro prefix and is semantically significant.
- Clock and power state: DSC top clocks, HPO top clocks, HDMI link/stream clocks, FRL memory power, AFMT memory power, DME memory power, VPG memory power, and HDMI borrow-buffer memory power fields.
- Packet scheduling state: send, continue, line-reference, line-number, immediate-send, immediate-send-pending, double-buffer pending, and packet missed/status fields for HDMI generic packets, VBI, GC, ACR, metadata, ISRC, MPEG, and audio infoframes.
- Counter and readback state: perfmon low/high counter values, DSC squared-error lower/upper words, maximum absolute-error fields, rate-buffer fullness fields, CRC result tribytes, ACR status N/CTS fields, and FIFO status/error fields.

Common packing patterns include single-bit control/status masks, 2-bit and 3-bit mode selectors, 5-bit DSC QP fields, 6-bit DSC BPG offset fields, 8-bit packet-control slots, 15-bit line-number fields with an adjacent EMP bit, 16-bit packed data/result fields, and full-width `0xFFFFFFFFL` read/write data fields.

## Dependencies And Integration

- This header is paired with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_offset.h`, which provides the corresponding MMIO register addresses.
- Direct include sites found in the repository are `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn36.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn36/irq_service_dcn36.c`, and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn36/dcn36_resource.c`.
- The generated names depend on the DCN 3.6 ASIC register-map address blocks, including `dce_dc_dsc*_dispdec_*`, `dce_dc_hpo_*`, `dce_dc_hpo_hdmi_*`, and `dce_dc_hpo_hdmi_stream_enc0_*` sub-blocks.
- Field encodings are only partially expressed here. Related enum values for HDMI TB encoder modes, packet controls, CRC sources, deep color, metadata enable, ACR behavior, and similar fields are defined outside this chunk, for example in AMD display enum headers.
- Actual register-table construction, macro expansion, volatile MMIO accessors, synchronization, IRQ routing, and hardware sequencing live in DCN 3.6 display implementation code outside this header slice.

## Risks And Invariants

- Generated register headers are high-impact data. A one-bit shift or mask error compiles cleanly but can program or decode the wrong hardware field.
- The chunk is not a standalone syntactic or semantic register group. It starts mid-register in `DSCC1_DSCC_MEM_POWER_CONTROL` and ends after only `HDMI_TB_ENC_ENCRYPTION_CONTROL__HDMI_EESS_ENABLE__SHIFT`.
- The DSC2 and DSC3 blocks are nearly mechanical repeats. Differences between instances should be validated against the ASIC register source rather than normalized by hand.
- Many registers contain status, pending, interrupt, ack, and clear-style fields next to ordinary control fields. Consumers must know which fields are read-only, write-one-to-clear, double-buffered, or frame-latched.
- DSC PPS fields are compact protocol data. Incorrect bit packing for bits-per-pixel, chunk size, RC thresholds, BPG offsets, QP ranges, native 4:2:0/4:2:2 flags, or slice geometry can cause display corruption without an obvious software fault.
- HDMI packet scheduling fields can interact with vblank timing and double buffering. Misusing line-reference, immediate-send, pending, EMP, or missed fields can drop or duplicate infoframes/metadata.
- Full-width and high-bit masks use the `L` suffix, including `0xFFFFFFFFL` and `0x80000000L`. Consumers should avoid signed arithmetic assumptions when combining masks.
- Memory power and clock gating fields are hardware-sensitive. Writing them out of sequence can affect register accessibility, packet generation, FIFO state, or DSC/HPO operation.

## Unresolved Cross-Chunk References

- Lines before 47072 contain the start of `DSCC1_DSCC_MEM_POWER_CONTROL`, including `DSCC_DEFAULT_MEM_LOW_POWER_STATE__SHIFT` and `DSCC_MEM_PWR_FORCE__SHIFT`, plus earlier DSC1 PPS definitions.
- Lines after 49514 contain the rest of `HDMI_TB_ENC_ENCRYPTION_CONTROL`, `HDMI_TB_ENC_MODE`, input FIFO status, `HDMI_TB_ENC_CRC_RESULT_1`, and following HPO DP stream encoder/APG blocks.
- Base register offsets for every macro in this chunk are outside the range in `dcn_3_6_0_offset.h`.
- Runtime users of individual fields are outside this generated header. The visible include sites identify DCN 3.6 DMUB, IRQ, and resource code as consumers, but this chunk does not show which fields are active in each path.
- Enum meanings, legal field values, access permissions, reset values, and write side effects must be resolved from hardware specs, generated enum headers, or the surrounding driver code.
- The final per-file analysis should reconcile this chunk with adjacent chunks to describe the complete repeated DSC/HPO/HDMI stream encoder register coverage for `dcn_3_6_0_sh_mask.h`.
