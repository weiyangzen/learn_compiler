## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h`

This chunk is a generated register bitfield header for the AMD DCN 2.0.0 display/audio path, specifically Azalia/HD-audio endpoint blocks. It exposes only preprocessor constants: `...__SHIFT` and `..._MASK` macros used to pack/unpack 32-bit MMIO register fields. The visible region covers output endpoint blocks `AZF0ENDPOINT5`, `6`, `7` and input endpoint blocks `AZF0INPUTENDPOINT0` through part of `3`.

Important symbol structure:
- Naming is systematic: `BLOCK_REGISTER__FIELD__SHIFT` and `BLOCK_REGISTER__FIELD_MASK`.
- `// addressBlock:` comments delimit hardware instances such as `azf0endpoint6_endpointind` and `azf0inputendpoint0_inputendpointind`.
- Repeated register families include converter capability/control (`...AUDIO_WIDGET_CAPABILITIES`, `...CONVERTER_FORMAT`, `...CHANNEL_STREAM_ID`, `...DIGITAL_CONVERTER`), pin capability/control (`...PIN_PARAMETER_CAPABILITIES`, `...WIDGET_CONTROL`, `...UNSOLICITED_RESPONSE`), sink/ELD-like metadata (`...SINK_INFO0`-`8`, `...AUDIO_DESCRIPTOR0`-`13`), timing/status (`...RESPONSE_LIPSYNC`, `...GTC_*`, `...LPIB*`, `...FORMAT_CHANGED`, `...AUDIO_*_INT_STATUS`), and IEC-60958 channel-status overrides (`...CODEC_CS_OVERRIDE_0`-`8`).
- Output endpoints expose HDMI/DP speaker/allocation and sink-description fields; input endpoints add input-specific status/infoframe fields such as `...RESPONSE_INPUT_PIN_SENSE`, `...INPUT_STATUS_CONTROL`, and `...INFOFRAME`.

Dependencies and integration role:
- This header has no code, includes, or types in the visible chunk; it depends on external driver code to supply register addresses and MMIO accessors.
- It is part of the hardware-programming ABI for the DRM AMD display stack: other code will combine these masks/shifts with register offset headers to program audio formats, channel routing, hotplug behavior, sink capabilities, and interrupt/status handling per endpoint.

Risks visible in this chunk:
- Heavy repetition makes copy/paste or generator defects hard to detect; a wrong endpoint prefix would still compile but program the wrong hardware block.
- Macros are untyped numeric literals (`...L`), so callers must handle width/sign/casting correctly.
- The chunk begins mid-line (`define AZF0ENDPOINT5...`), so this first macro is incomplete in the excerpt and should not be trusted without the previous chunk.
- Because this is only a partial view, some endpoint blocks are complete here and others are truncated, so symmetry should not be assumed beyond what is shown.

Study notes:
- Learn one endpoint family first, then diff the others; `ENDPOINT6` and `ENDPOINT7` are near-clones and show the template clearly.
- Treat output and input endpoints separately: output blocks focus on sink descriptors and playback formatting, while input blocks add presence-detect, channel-allocation capture, and incoming audio/infoframe state.
- `AUDIO_DESCRIPTOR*`, `SINK_INFO*`, `CHANNEL_SPEAKER`, and `CS_OVERRIDE_*` are the highest-signal areas if the goal is HDMI/DP audio capability negotiation or channel-status programming.

