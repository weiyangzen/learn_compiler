## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h`

This chunk is a partial register-field definition header for AMD DCN 2.0 audio/Azalia hardware. It provides `#define` pairs of `__SHIFT` and `__MASK` constants for packing/unpacking MMIO register fields, specifically for `AZF0ENDPOINT1` through `AZF0ENDPOINT5` address blocks. The chunk starts mid-definition and ends mid-definition, so it is not a complete view of the file.

Important symbol families visible here:
- Converter capability/control fields such as `...CODEC_CONVERTER_PARAMETER_AUDIO_WIDGET_CAPABILITIES`, `...CONTROL_CONVERTER_FORMAT`, `...CONTROL_CHANNEL_STREAM_ID`, `...CONTROL_DIGITAL_CONVERTER`, `...CONTROL_RAMP_RATE`, and `...CONTROL_GTC_EMBEDDING`.
- Pin capability/control fields such as `...CODEC_PIN_PARAMETER_CAPABILITIES`, `...UNSOLICITED_RESPONSE`, `...WIDGET_CONTROL`, `...CHANNEL_SPEAKER`, `...MULTICHANNEL_ENABLE`, `...MULTICHANNEL_ENABLE2`, and `...MULTICHANNEL_MODE`.
- Sink/EDID-adjacent metadata registers such as `...SINK_INFO0` through `...SINK_INFO8`, plus descriptor arrays `...AUDIO_DESCRIPTOR0` through `...AUDIO_DESCRIPTOR13`.
- Status/interrupt-related fields such as `...AUDIO_ENABLE_STATUS`, `...AUDIO_ENABLED_INT_STATUS`, `...AUDIO_DISABLED_INT_STATUS`, and `...AUDIO_FORMAT_CHANGED_INT_STATUS`.
- IEC 60958 channel-status override fields `...PIN_CONTROL_CODEC_CS_OVERRIDE_0` through `_8`, which are relevant to digital audio framing and metadata.

Dependencies and integration role:
- The header depends only on the C preprocessor; it exports numeric constants rather than functions or types.
- The naming scheme couples it tightly to AMD DRM DCN register programming code: callers can combine `SHIFT`/`MASK` values with register read/write helpers to encode audio stream format, channel mapping, HDMI/DP sink properties, lip-sync, HBR, and GTC presentation-time behavior.
- The repeated endpoint blocks indicate a replicated hardware programming model per audio endpoint. The field layouts are largely identical across endpoints 1-5 in this chunk, which lets driver code reuse per-endpoint programming logic while swapping base register blocks.

Risks:
- This is highly duplication-heavy; a wrong constant in one endpoint block could silently misprogram only a subset of outputs.
- There is no type safety or semantic guardrail: using the wrong endpoint’s macro or mixing `MASK`/`SHIFT` pairs across registers would still compile.
- Bitfield-heavy areas like `...CONVERTER_FORMAT`, multichannel enable maps, and `...CONFIGURATION_DEFAULT` are especially error-prone because multiple subfields share one register word.
- The chunk is incomplete at both ends, so any research note should avoid assuming coverage of endpoint0, later endpoints, or surrounding helper macros.

Study notes:
- Treat each `__SHIFT`/`__MASK` pair as the ABI surface between driver code and hardware register layout.
- The most central programming registers in this chunk are the converter format/stream ID/digital converter controls, pin speaker/channel descriptors, and sink-info blocks.
- The repeated endpoint pattern suggests a good reading strategy: understand one full endpoint block first, then diff later endpoint blocks for layout changes rather than rereading every macro line-by-line.
