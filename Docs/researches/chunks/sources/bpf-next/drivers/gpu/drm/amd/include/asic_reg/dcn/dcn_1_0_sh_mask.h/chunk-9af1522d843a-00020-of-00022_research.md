## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_sh_mask.h`

This chunk is a generated-style register bitfield header for DCN 1.0 audio/display hardware, specifically Azalia/HDA-related blocks under AMD DRM. It contains only `#define` constants for field `__SHIFT` and `__MASK` values, so its purpose is to let driver code pack/unpack MMIO register fields without hardcoding bit positions. The excerpt starts mid-token (`efine ...`), so the first macro is incomplete and this is clearly only a partial view of the file.

Important visible symbol families:
- `AZALIA_F2_CODEC_INPUT_PIN_*`: input-pin control/status for function 2 codec blocks, including multichannel enable/mute/channel-ID fields, LPIB snapshotting, infoframe/channel-status capture, and pin/widget capability reporting.
- `AZALIA_F2_CODEC_ROOT_*` and `AZALIA_F2_CODEC_FUNCTION_*`: root/function-level HDA codec metadata and controls such as vendor/device ID, power state, subordinate node count, supported rates/formats, reset, subsystem ID.
- `AZF0STREAM[0-15]_AZALIA_*`: per-stream FIFO sizing and latency/cumulative request counters. The repeated shape suggests one register template instantiated across many stream indices.
- `AZF0ENDPOINT[0-3]_AZALIA_F0_CODEC_*`: per-endpoint converter/pin controls for digital audio output over display links. Visible fields cover converter format, stream/channel IDs, digital converter status bits, supported rates, ramp rate, GTC embedding, sink info, unsolicited responses, HBR, lipsync, hot-plug, format-change interrupts, multichannel routing, and IEC 60958 channel-status override registers.

Dependencies and integration role:
- This header depends on external register access helpers elsewhere in the AMD display stack; by itself it provides no behavior.
- It is effectively part of the hardware ABI layer: other driver code will combine these masks/shifts with MMIO register addresses from companion headers to program HDMI/DP audio transport, query sink descriptors, manage stream timing, and service audio-related interrupts.
- The `addressBlock:` comments show the hardware grouping the rest of the driver is expected to follow (`azroot_f2codecind`, `azf0streamN_streamind`, `azf0endpointN_endpointind`).

Risks:
- The file is highly repetitive; copy/paste or generation errors would be hard to spot and could silently target the wrong endpoint/stream.
- These macros encode hardware contract exactly; any incorrect mask/shift causes wrong bit programming rather than compile failures.
- Endpoint-local names are almost identical across `ENDPOINT0`/`1`/`2`/`3`, so call sites are prone to using the wrong block if indexing logic is weak.
- Because the chunk is truncated, endpoint 3 definitions are incomplete here; do not assume the visible endpoint set or block coverage is exhaustive.

Study notes:
- Treat this as a field dictionary, not logic.
- Read by block pattern: root/function metadata, stream telemetry, then per-endpoint converter/pin/audio-descriptor control.
- The most integration-relevant visible fields for HDMI/DP audio bring-up are converter format/stream ID, multichannel enable tables, sink info/audio descriptors, HBR/lipsync, hot-plug/audio-enabled bits, and format-change interrupt status.
- If tracing runtime behavior, pair these macros with register address headers and the DRM AMD code that reads/writes Azalia endpoint registers.
