## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h`

This chunk is the tail of a register-field definition header for DCN 3.0.2 audio input endpoints. It provides only preprocessor constants: `__SHIFT` and `__MASK` macros for packed hardware registers, covering the end of `AZF0INPUTENDPOINT4_*` and full blocks for `AZF0INPUTENDPOINT5_*`, `6_*`, and `7_*`, then closes the header with `#endif`. The visible role is to define the bit-level contract for Azalia/HD-audio codec input endpoint registers, especially HDMI/DP audio path control and status.

Important symbol families:
- `*_AUDIO_WIDGET_CAPABILITIES`, `*_STREAM_FORMATS`, `*_SUPPORTED_SIZE_RATES`: capability discovery fields for converter and pin widgets.
- `*_CONVERTER_FORMAT`, `*_CHANNEL_STREAM_ID`, `*_DIGITAL_CONVERTER`: runtime programming fields for channel count, sample format/rate, stream ID, and digital audio flags like `DIGEN`, `NON_AUDIO`, `PRO`, `COPY`, `KEEPALIVE`.
- `*_PIN_PARAMETER_CAPABILITIES`, `*_WIDGET_CONTROL`, `*_RESPONSE_INPUT_PIN_SENSE`: pin capabilities and input-enable/presence/impedance reporting.
- `*_MULTICHANNEL_ENABLE` and `*_MULTICHANNEL_ENABLE2`: per-lane enable/mute/channel-ID packing for channels `0..7`.
- `*_RESPONSE_HBR`, `*_CHANNEL_ALLOCATION`, `*_HOT_PLUG_CONTROL`, `*_UNSOLICITED_RESPONSE(_FORCE)`, `*_INFOFRAME`: HDMI/DP audio transport status and notification plumbing.
- `*_RESPONSE_CONFIGURATION_DEFAULT`: packed jack/default-device/location metadata, repeated identically across endpoints.

Dependencies and integration:
- This header depends only on the C preprocessor, but semantically it is coupled to MMIO/register access code elsewhere that reads/writes DCN audio registers.
- The naming convention encodes the hardware block hierarchy: endpoint number, widget/register name, then bitfield name. Consumers must combine these masks/shifts with raw register values.
- Because these constants define exact bit positions, they are ABI-like with respect to the GPU hardware interface: any mismatch corrupts register programming.

Risks:
- The file is highly repetitive; endpoint-number mixups are an obvious maintenance hazard.
- There is no type safety or helper abstraction here, so callers can easily apply a mask from one register or endpoint to another.
- `L`-suffixed masks and fully packed `0xFFFFFFFFL` fields assume the usual kernel integer-width expectations; careless casting in consumers could still cause truncation/sign issues.
- Several fields are semantically dense (`CHANNEL_ALLOCATION`, unsolicited-response payloads, config-default packing), so incorrect decoding can produce subtle HDMI/DP audio bugs rather than immediate failures.

Study notes:
- Treat this as generated register metadata, not behavior.
- The repeated endpoint 5/6/7 layouts suggest a uniform per-input-endpoint hardware template; once one block is understood, the others are mostly mechanical copies with the endpoint index changed.
- For reading callers, the most important fields in this chunk are likely converter format, multichannel routing, HBR enablement, hot-plug/audio-enabled state, and infoframe/channel-allocation packing.
