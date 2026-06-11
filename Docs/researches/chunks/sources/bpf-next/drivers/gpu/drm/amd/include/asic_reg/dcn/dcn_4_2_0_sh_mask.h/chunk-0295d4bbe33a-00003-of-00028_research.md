## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`

This chunk is a register bitfield-definition slice for AMD DCN 4.2.0 Azalia audio hardware. It contains only preprocessor constants, mainly `__SHIFT` and `__MASK` macros, for endpoint-local register layouts. The visible range covers the end of `AZF0ENDPOINT4`, then extensive repeated blocks for `AZF0ENDPOINT5`, `6`, `7`, and the start of `AZF0INPUTENDPOINT0` and `1`.

Important symbol families:
- Output endpoint blocks: `AZF0ENDPOINT{4..7}_...`
- Input endpoint blocks: `AZF0INPUTENDPOINT{0..1}_...`
- Common register groups repeated per endpoint:
  - converter capabilities/control: `...AUDIO_WIDGET_CAPABILITIES`, `...CONVERTER_FORMAT`, `...CHANNEL_STREAM_ID`, `...DIGITAL_CONVERTER`
  - pin capabilities/control: `...PIN_PARAMETER_CAPABILITIES`, `...UNSOLICITED_RESPONSE`, `...WIDGET_CONTROL`
  - HDMI/DP sink/audio metadata: `...CHANNEL_SPEAKER`, `...ACP_DATA`, `...AUDIO_DESCRIPTOR{0..13}`, `...SINK_INFO{0..8}`, `...RESPONSE_LIPSYNC`, `...RESPONSE_HBR`
  - multichannel routing: `...MULTICHANNEL_ENABLE`, `...MULTICHANNEL_ENABLE2`, `...MULTICHANNEL_MODE`
  - status/interrupt/timing: `...AUDIO_ENABLE_STATUS`, `...AUDIO_ENABLED_INT_STATUS`, `...AUDIO_DISABLED_INT_STATUS`, `...AUDIO_FORMAT_CHANGED_INT_STATUS`, `...LPIB*`, `...FORMAT_CHANGED`
  - IEC 60958 channel-status override fields: `...CODEC_CS_OVERRIDE_{0..8}`

Dependencies and integration role:
- This header is purely definitional and is meant to be included by MMIO/programming code that reads or writes these registers.
- The macros are structured for standard bitfield composition/extraction patterns: use `MASK` to isolate a field and `SHIFT` to place or decode it.
- The repeated endpoint numbering shows the hardware/software contract exposes many near-identical audio endpoints, so higher-level driver code can program per-link or per-pin behavior by selecting the correct endpoint prefix.

Notable visible configuration semantics:
- Output endpoints expose HDMI/DP-oriented fields such as sink descriptors, HBR enable/capability, speaker/channel allocation, lipsync, and audio descriptors.
- Input endpoints add receiver-side concepts: `PRESENCE_DETECT`, `INPUT_STATUS_CONTROL`, `INFOFRAME`, and split multichannel enables across channels `0..7`.
- Several fields are full-width (`0xFFFFFFFFL`), indicating whole-register payload/status values rather than subfields.
- `HOT_PLUG_CONTROL`, `REMOTE_KEEPALIVE`, and unsolicited-response controls suggest interrupt/event-driven interaction with sink/source changes.

Risks:
- Heavy macro duplication across endpoints makes copy/paste or generation errors hard to spot.
- There is no type safety; mixing endpoint prefixes or using the wrong register family would silently produce incorrect bit operations.
- Similar names with small distinctions (`MULTICHANNEL_ENABLE` vs `MULTICHANNEL_ENABLE2`, output vs input pin control) are easy to misuse.
- Full-register masks and raw numeric shifts require callers to preserve unrelated bits correctly during read-modify-write sequences.

Study notes:
- Treat this file as ABI-facing hardware description, not logic.
- Learn one endpoint block deeply, then map the same pattern across other endpoints.
- Output path study order from this chunk: converter format/stream ID -> digital converter enable -> sink/audio descriptor data -> multichannel routing -> interrupt/status.
- Input path study order: converter format -> pin sense/presence detect -> widget input enable -> multichannel enables -> input status/infoframe.
