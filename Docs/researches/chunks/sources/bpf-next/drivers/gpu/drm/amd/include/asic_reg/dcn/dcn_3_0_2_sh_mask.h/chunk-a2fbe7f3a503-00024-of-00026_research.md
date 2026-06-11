## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h`

This chunk is a generated register-field mask header for DCN 3.0.2 Azalia/HD-audio endpoint blocks. It does not implement behavior; it defines C preprocessor constants mapping hardware register bitfields to `__SHIFT` and `*_MASK` values so driver code can pack/unpack MMIO register contents safely and consistently.

Important symbol groups visible here:
- Tail of `AZF0ENDPOINT1_*`, then full repeated layouts for `AZF0ENDPOINT2_*` through `AZF0ENDPOINT5_*`, and start of `AZF0ENDPOINT6_*`.
- Converter capability/control fields:
  - `...CODEC_CONVERTER_PARAMETER_AUDIO_WIDGET_CAPABILITIES`
  - `...CONVERTER_FORMAT`
  - `...CHANNEL_STREAM_ID`
  - `...DIGITAL_CONVERTER`
  - `...SUPPORTED_SIZE_RATES`
  - `...STRIPE_CONTROL`
  - `...GTC_EMBEDDING` and `...GTC_COUNTER_DELTA{,_MIN,_MAX}`
- Pin capability/control fields:
  - `...PIN_PARAMETER_CAPABILITIES`
  - `...UNSOLICITED_RESPONSE`
  - `...RESPONSE_PIN_SENSE`
  - `...WIDGET_CONTROL`
  - `...CHANNEL_SPEAKER`
  - `...AUDIO_DESCRIPTOR0..13`
  - `...SINK_INFO0..8`
  - `...HOT_PLUG_CONTROL`
  - `...UNSOLICITED_RESPONSE_FORCE`
  - `...RESPONSE_CONFIGURATION_DEFAULT`
  - `...MULTICHANNEL_ENABLE`, `...MULTICHANNEL_ENABLE2`, `...MULTICHANNEL_MODE`
  - `...CODEC_CS_OVERRIDE_0..8`
  - `...FORMAT_CHANGED`
  - `...REMOTE_KEEPALIVE`
  - audio enable/disable/format-change interrupt status registers

Dependencies and integration role:
- These macros are meant to be consumed by other AMD DRM driver code that reads/writes endpoint registers; the naming assumes paired register-address headers and register access helpers elsewhere.
- The `addressBlock:` comments show per-endpoint register bank partitioning (`azf0endpointN_endpointind`), indicating the same logical register layout is instantiated per audio endpoint.
- The field set strongly ties this header to HDMI/DP audio programming: ELD/sink info, speaker/channel allocation, IEC 60958 channel-status override, HBR, lipsync, hotplug/audio-enabled state, and unsolicited response signaling.

Risks:
- This is low-level hardware-contract data; any wrong mask/shift silently corrupts register programming.
- Heavy repetition across endpoints makes copy/paste or generator bugs hard to notice in review.
- No typing or helper abstractions here: consumers must correctly pair `MASK` and `SHIFT`, and use the right endpoint prefix.
- The chunk is partial: it starts mid-definition and ends mid-`AZF0ENDPOINT6_AZALIA_F0_CODEC_CONVERTER_CONTROL_CONVERTER_FORMAT`, so completeness cannot be assessed from this excerpt alone.

Study notes:
- Treat the file as generated ASIC metadata, not hand-authored logic.
- Read by register family, not linearly: the same schema repeats per endpoint.
- A useful mental split is:
  - converter stream-format/control fields,
  - pin capabilities/state,
  - sink/ELD-like descriptor fields,
  - interrupt/status/change-notification fields.
- Endpoint 2-5 appear structurally identical in this chunk, which suggests shared programming logic elsewhere parameterized only by endpoint index.
