## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_offset.h`

This chunk is the tail of a generated register-offset header for DCN 2.1 AMD display/audio hardware. It defines `#define` constants only: no code paths, types, or logic. The visible portion maps Azalia/HDA-style indirect register indices for `AZF0` output endpoints `0..7` and input endpoints `0..7`, with comments marking each `addressBlock` and `base address: 0x0`.

Important symbol families:
- Output endpoint blocks: `ixAZF0ENDPOINT{N}_...` for `N=0..7`.
- Input endpoint blocks: `ixAZF0INPUTENDPOINT{N}_...` for `N=0..7`.
- Common output converter/pin controls include:
  - converter setup: `...CONVERTER_FORMAT`, `...CHANNEL_STREAM_ID`, `...DIGITAL_CONVERTER`
  - capability queries: `...AUDIO_WIDGET_CAPABILITIES`, `...STREAM_FORMATS`, `...SUPPORTED_SIZE_RATES`
  - timing/counter controls: `...GTC_EMBEDDING`, `...GTC_COUNTER_DELTA{,_MIN,_MAX}`
  - sink/EDID-like audio metadata: `...AUDIO_DESCRIPTOR0..13`, `...SINK_INFO0..8`
  - hotplug / unsolicited response / configuration / status: `...HOT_PLUG_CONTROL`, `...UNSOLICITED_RESPONSE{,_FORCE}`, `...DIGITAL_OUTPUT_STATUS`
  - transport/buffer timing: `...LPIB`, `...LPIB_SNAPSHOT_CONTROL`, `...LPIB_TIMER_SNAPSHOT`
  - audio event/status registers: `...AUDIO_ENABLE_STATUS`, `...AUDIO_ENABLED_INT_STATUS`, `...AUDIO_DISABLED_INT_STATUS`, `...AUDIO_FORMAT_CHANGED_INT_STATUS`
- Input endpoint blocks mirror the converter/pin model but are smaller; notable input-only names here are `...CHANNEL_ALLOCATION`, `...INPUT_STATUS_CONTROL`, and `...INFOFRAME`.

Dependencies and integration role:
- This header is ABI-like data for low-level driver code that needs exact register indices. The naming strongly suggests it is paired with code that selects an endpoint block and performs indirect register access; the repeated per-endpoint offsets show the same register layout replicated across endpoints.
- The chunk depends only on the C preprocessor and surrounding include guards; semantically it depends on consumers honoring these exact numeric offsets.

Risks:
- High duplication means any generation or transcription error can silently affect only one endpoint block while looking visually correct.
- Because values repeat across endpoint numbers, consumers must combine the right endpoint selector with the right `ix...` macro; using endpoint-`N` constants with the wrong selected block would program the wrong codec node.
- This chunk starts mid-token (`ETER_AUDIO_WIDGET_CAPABILITIES`), so it is not a standalone-valid view; that looks like chunk truncation rather than a reliable source defect.
- These constants are hardware-contract sensitive. Renames are low risk, numeric changes are high risk.

Study notes:
- Read the file as a table, not as handwritten code.
- Output endpoints expose richer sink/output state: descriptors, sink info, channel speaker mapping, codec CS override, wireless-display/keepalive, and enable/format interrupts.
- Input endpoints expose a narrower capture/ingest surface: format, stream ID, multichannel enable, channel allocation, LPIB timing, and infoframe/status.
- The repeated `0x0001..0x006e` pattern across endpoints is the main structural fact in this chunk.
