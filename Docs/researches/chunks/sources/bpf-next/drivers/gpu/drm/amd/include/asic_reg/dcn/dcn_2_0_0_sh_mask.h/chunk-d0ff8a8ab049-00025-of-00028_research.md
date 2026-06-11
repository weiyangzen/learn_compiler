## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h`

This chunk is a generated register-field mask header for AMD DCN 2.0 display/audio hardware. It contains only `#define` constants for bit `__SHIFT` and `__MASK` values, so its purpose is to give low-level driver code a stable map from symbolic field names to packed MMIO register layouts. The visible span is heavily focused on Azalia/HDA audio transport, codec endpoint control, CRC/latency telemetry, plus legacy VGA indexed register blocks.

Important visible symbol families:
- `AZSTREAM5..7_OUTPUT_STREAM_DESCRIPTOR_*`: output DMA/HDA stream control fields such as `STREAM_RESET`, `STREAM_RUN`, interrupt enables, `FIFO_READY`, buffer position, cyclic buffer length, last valid index, FIFO size, PCM format, and BDL base pointers. These are the core per-stream programming knobs for audio playback engines.
- `SEQ*`, `CRT*`, `GRA*`, `ATTR*`: legacy VGA sequencer, CRT controller, graphics controller, and attribute controller indexed-register fields. These expose classic VGA timing/memory-mode state (`H_TOTAL`, `V_TOTAL`, `DISP_START`, cursor, byte/word mode, palette, etc.), showing this header also serves compatibility/display-init paths.
- `AZALIA_F2_CODEC_*` and `AZALIA_F2_CODEC_INPUT_*`: codec function-group, converter, pin-widget, sink-info, infoframe, lip-sync, HBR, multichannel, IEC-60958 channel-status override, and pin capability fields for audio endpoint node programming. Visible fields cover both output and input sides.
- `AUDIO_DESCRIPTOR*`, `SINK_DESCRIPTION*`, `AZALIA_*CRC*`, `AZF0STREAM*`, `AZF0ENDPOINT0/1_*`: ELD/sink capability descriptors, per-channel CRC result capture, per-stream latency accounting, and F0 endpoint control/status blocks.

Dependencies and integration role:
- This header is not executable on its own; it is meant to be included by AMD DRM display/audio code that already knows register addresses and has MMIO read/write helpers.
- These masks typically pair with separate address-offset headers and bitfield helper macros/functions to compose register writes and decode status reads.
- The values form part of the hardware programming contract, so they are ABI-relevant at the device interface level even though they are internal kernel constants.

Risks and maintenance notes:
- The chunk starts mid-definition (`TREAM4...`), so this is only a partial view; `AZSTREAM4` is incomplete here and should not be treated as fully represented.
- Numbered blocks are mechanically repetitive (`AZSTREAM5/6/7`, `AZF0STREAM0..15`, `AUDIO_DESCRIPTOR0..13`, etc.), which reduces design ambiguity but increases copy/paste misuse risk in handwritten call sites.
- Field names like `*_UNIMPLEMENTED_BITS`, `*_ALIAS`, `FORMAT_CHANGED`, `KEEPALIVE`, and split lower/upper address words indicate places where alignment, reserved bits, or event-ack sequencing matter; incorrect masking would directly misprogram hardware.
- Because this is a mask header only, behavioral meaning such as valid enum values, reset defaults, or sequencing requirements is not visible here and must come from the consuming driver logic or hardware spec.

Study notes:
- Read this as a catalog of hardware register schemas, not business logic.
- The main conceptual clusters in this chunk are: HDA stream DMA descriptors, codec node verbs/registers, HDMI/DP sink capability exposure, debug/telemetry counters, and VGA compatibility registers.
- When tracing usage, follow one family end-to-end: e.g. stream descriptor control/status -> PCM format -> BDL pointers -> LPIB/CRC/latency counters -> endpoint sink/descriptor reporting.
