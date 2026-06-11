## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h`

This chunk is the tail of a generated register bitfield header for DCN 2.0, specifically Azalia/HD-audio codec input endpoint blocks `AZF0INPUTENDPOINT3` through `AZF0INPUTENDPOINT7`. It contains only preprocessor constants: paired `__SHIFT` and `__MASK` macros that describe how software extracts or programs individual fields within 32-bit hardware registers.

Important symbol families repeat per endpoint, which is the main structural fact to study. Each endpoint exposes the same register schema:
- Converter capability/control fields such as `...AUDIO_WIDGET_CAPABILITIES`, `...CONVERTER_FORMAT`, `...CHANNEL_STREAM_ID`, `...DIGITAL_CONVERTER`, `...STREAM_FORMATS`, and `...SUPPORTED_SIZE_RATES`.
- Pin capability/control fields such as `...PIN_PARAMETER_CAPABILITIES`, `...UNSOLICITED_RESPONSE`, `...RESPONSE_INPUT_PIN_SENSE`, `...WIDGET_CONTROL`, `...HOT_PLUG_CONTROL`, `...CHANNEL_ALLOCATION`, `...INFOFRAME`, and `...RESPONSE_CONFIGURATION_DEFAULT`.
- Multi-lane audio routing fields split across `...MULTICHANNEL_ENABLE` and `...MULTICHANNEL_ENABLE2`, covering channels `0-7` with per-channel `ENABLE`, `MUTE`, and `CHANNEL_ID` subfields.
- Runtime/status-oriented fields like `...LPIB`, `...LPIB_TIMER_SNAPSHOT`, `...LPIB_SNAPSHOT_CONTROL`, and `...INPUT_STATUS_CONTROL`.
- HBR-related flags via `...RESPONSE_HBR__HBR_CAPABLE` and `...HBR_ENABLE`.

Dependencies are minimal at the language level: this header depends only on C preprocessor inclusion. Functionally, it depends on surrounding register-definition infrastructure that supplies register addresses and read/write helpers; this file only defines bit layouts, not offsets or accessors. The `addressBlock:` comments show the logical grouping by hardware block, which is useful when correlating these masks with register indices elsewhere.

Integration role: this header is ABI-relevant because these constants encode the hardware contract directly. Driver code uses them to pack/unpack register values without hardcoding literals. The repeated endpoint blocks imply that higher-level audio/display code can apply identical logic across multiple input endpoints by swapping register base/address selection while reusing the same field semantics.

Risks and maintenance notes:
- The file is highly repetitive and appears machine-generated; manual edits are error-prone, especially copy/paste mistakes across endpoint numbers.
- A truncated first line in this chunk (`L_MULTICHANNEL_ENABLE2__MULTICHANNEL7_MUTE_MASK ...`) shows this is a partial tail view; researchers should confirm nearby definitions in the full file before drawing conclusions about completeness for endpoint 3.
- The `SHIFT`/`MASK` pairs must stay synchronized. Any consumer that shifts by one macro and masks by another endpoint/register family would silently corrupt hardware programming.
- Large 32-bit masks like `0x80000000L` and `0xFFFFFFFFL` are common; consumers need correct unsigned handling to avoid sign bugs in C expressions.

Study notes:
- Treat each register family as a schema template and compare only the endpoint prefix (`3` through `7`); the field layouts are effectively identical.
- `MULTICHANNEL_ENABLE` plus `MULTICHANNEL_ENABLE2` is the clearest example of register packing strategy: four channels per 32-bit register, each channel occupying an enable bit, mute bit, and 4-bit channel ID.
- `RESPONSE_CONFIGURATION_DEFAULT` is a dense descriptor register worth memorizing because it packs sequence, association, misc, color, connection type, default device, location, and port connectivity into one word.
- `INFOFRAME`, `CHANNEL_ALLOCATION`, and `DIGITAL_CONVERTER` fields are likely the most integration-sensitive for HDMI/DP audio behavior, while `LPIB*` and `INPUT_STATUS_CONTROL` are more status/telemetry oriented.
