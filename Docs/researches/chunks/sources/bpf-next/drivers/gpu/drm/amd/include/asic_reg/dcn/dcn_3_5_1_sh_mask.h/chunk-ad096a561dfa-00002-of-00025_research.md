## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h`

This chunk is a generated-style AMD DCN 3.5.1 register bitfield header. It defines `_SHIFT` and `_MASK` macros for Azalia HD-audio codec endpoint registers, mainly for DisplayPort/HDMI audio routing inside the AMD DRM display stack. There is no executable logic here; the file supplies ABI-sensitive constants used by driver code to pack, unpack, and update MMIO register fields.

Important symbol families visible:

- `AZF0ENDPOINT3` through `AZF0ENDPOINT7`: repeated output endpoint definitions for converter and pin-control registers.
- `AZF0INPUTENDPOINT0` and start of `AZF0INPUTENDPOINT1`: input endpoint equivalents.
- Converter capability/control fields:
  - `...AUDIO_WIDGET_CAPABILITIES`
  - `...CONVERTER_FORMAT`
  - `...CHANNEL_STREAM_ID`
  - `...DIGITAL_CONVERTER`
  - `...SUPPORTED_SIZE_RATES`
  - `...STRIPE_CONTROL`
  - `...GTC_EMBEDDING`
- Pin capability/control fields:
  - `...PIN_PARAMETER_CAPABILITIES`
  - `...UNSOLICITED_RESPONSE`
  - `...WIDGET_CONTROL`
  - `...CHANNEL_SPEAKER`
  - `...AUDIO_DESCRIPTOR0` through `...AUDIO_DESCRIPTOR13`
  - `...MULTICHANNEL_ENABLE`, `...MULTICHANNEL_ENABLE2`, `...MULTICHANNEL_MODE`
  - `...RESPONSE_LIPSYNC`, `...RESPONSE_HBR`
  - `...SINK_INFO0` through `...SINK_INFO8`
  - `...HOT_PLUG_CONTROL`
  - `...RESPONSE_CONFIGURATION_DEFAULT`
- IEC 60958 channel-status override fields:
  - `...CODEC_CS_OVERRIDE_0` through `...CODEC_CS_OVERRIDE_8`, covering source number, clock accuracy, word length, sampling frequency, CGMS-A, MPEG surround info, and channel numbers.

Dependencies are implicit: consumers must combine these masks/shifts with register addresses from related DCN 3.5.1 register headers and with AMD display register access helpers. The naming convention strongly suggests use by generated register macros such as `REG_GET`, `REG_SET`, or similar AMDGPU/DC helpers, but those helpers are not visible in this chunk.

Integration role: these definitions bridge hardware register layout and C driver code. Audio enable/disable interrupts, hotplug audio state, HBR capability, multichannel layout, sink metadata, LPIB snapshots, GTC timing, and HDMI/DP audio descriptors all depend on these constants being exact. The repeated endpoint blocks let common driver logic address multiple audio endpoints using endpoint-specific macro names.

Risks:

- This file is highly duplication-heavy. A single wrong mask or shift in one endpoint block can affect only that connector/audio endpoint and be hard to spot by inspection.
- Several fields use high-bit masks such as `0x80000000L` and full-register masks like `0xFFFFFFFFL`; signedness and integer width matter when used in expressions.
- The chunk begins mid-token and ends mid-definition, so file guards, includes, earlier endpoint definitions, and trailing input endpoint fields are not visible.
- Manual edits are risky. The structure appears generated from hardware register specifications, so updates should come from the same generator/source data when possible.

Study notes: treat this as a hardware contract, not ordinary application code. The useful reading pattern is to group macros by endpoint and register, then verify that each `_MASK` aligns with its `_SHIFT`. For example, 4-bit channel fields use masks like `0x000000F0L` with shift `0x4`, while one-bit status fields use masks like `0x00000001L`, `0x00000010L`, or `0x80000000L` depending on bit position.
