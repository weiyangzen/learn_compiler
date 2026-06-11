## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`

This chunk is a generated-style AMD DCN 4.1.0 register bitfield mask/shift header. The visible portion defines `#define` constants for Azalia HD-audio endpoint indirect register fields, mostly for endpoints 3 through 6, with the start/end showing partial endpoint 2 and endpoint 7 content.

Important symbol pattern:

- Register blocks are grouped by comments such as `// addressBlock: azf0endpoint3_endpointind`.
- Each register field has paired constants:
  - `...__FIELD__SHIFT`
  - `...__FIELD_MASK`
- Prefixes identify replicated hardware endpoints: `AZF0ENDPOINT3_`, `AZF0ENDPOINT4_`, `AZF0ENDPOINT5_`, `AZF0ENDPOINT6_`, and partial `AZF0ENDPOINT7_`.
- Registers cover HDMI/DP audio codec converter and pin-control state:
  - converter capabilities and format: `CODEC_CONVERTER_PARAMETER_AUDIO_WIDGET_CAPABILITIES`, `CONVERTER_FORMAT`, `CHANNEL_STREAM_ID`
  - digital converter status/config: `DIGEN`, `V`, `VCFG`, `COPY`, `NON_AUDIO`, `CC`, `KEEPALIVE`
  - supported stream/rate capabilities
  - pin capabilities, unsolicited response controls, pin sense, widget output enable
  - speaker/channel allocation, ACP data, audio descriptors `0` through `13`
  - multichannel enable/mute/channel-id controls
  - sink info fields, including manufacturer/product IDs, port IDs, and sink description bytes
  - hot-plug audio/clock state
  - IEC 60958 channel-status override fields
  - LPIB snapshot/timer/audio position fields
  - audio enabled/disabled/format-changed interrupt status fields
  - endpoint fine-grain clock-gating repeat disable: `ENDPOINT_FGCG_REP_DIS`

Dependencies are implicit C preprocessor use only. This chunk contains no functions, structs, includes, or build logic. Consumers are expected to combine these constants with register access helpers elsewhere, using masks and shifts to pack/unpack 32-bit MMIO register values.

Integration role: this header is ABI/binary-tooling-relevant in the sense that it encodes hardware register layout. Driver code can safely avoid magic numbers by using these definitions when programming DCN Azalia audio endpoints. The repeated endpoint blocks indicate identical field layouts across multiple audio endpoints, differing only by endpoint prefix.

Risks and cautions:

- The chunk begins and ends mid-file; the first token `0000001L` and final `AZF0ENDPOINT7_AZALIA_F0_CODEC_PIN_CONTROL_SPEAKER_` line are incomplete in this view.
- Values must match hardware specification exactly. A single wrong mask or shift can corrupt adjacent register fields.
- Several masks span high bits, e.g. `0x80000000L`, `0xFFFFFFFFL`, and `0xF0000000L`; users should use unsigned-width-aware operations when composing values.
- The repeated endpoint definitions are easy to edit inconsistently. Mechanical generation or diffing against the authoritative register source is safer than manual edits.
- Field names such as `AUDIO_ENABLED_MASK_MASK` are awkward but deliberate: the register field appears to be named `AUDIO_ENABLED_MASK`, producing a doubled suffix.

Study notes: read the macro names as `ENDPOINT + REGISTER + FIELD + SHIFT/MASK`. For example, `AZF0ENDPOINT4_AZALIA_F0_CODEC_PIN_CONTROL_HOT_PLUG_CONTROL__AUDIO_ENABLED_MASK` selects bit 31 of endpoint 4 hot-plug control, while `...__AUDIO_ENABLED__SHIFT` gives the corresponding shift `0x1f`. The endpoint blocks in this chunk are structurally repetitive, so understanding one endpoint block largely explains the others visible here.
