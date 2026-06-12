# Chunk Research: chunk_37435ee90775_0028

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h`  
Line range: 66950-68033

## Scope Notes

This chunk is the final section of the generated DCN 2.0.0 shift/mask header for AMD GPU display/audio register fields. It starts inside the `AZF0INPUTENDPOINT3` input-pin-control field definitions, contains complete repeated `azf0inputendpoint4_inputendpointind`, `azf0inputendpoint5_inputendpointind`, and `azf0inputendpoint6_inputendpointind` address-block macro sets, contains the full visible `azf0inputendpoint7_inputendpointind` macro set, and then closes the header's include guard with `#endif`.

The chunk contains no executable C logic, functions, structs, or runtime initialization. Its API surface is a dense set of preprocessor constants defining bit shifts and masks for Azalia/HD-audio input converter and input pin indirect registers.

## APIs And Register Field Constants

The exported interface in this chunk is the generated macro namespace:

- Tail of `AZF0INPUTENDPOINT3_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_*`, covering the end of `UNSOLICITED_RESPONSE_FORCE`, all of `RESPONSE_CONFIGURATION_DEFAULT`, `LPIB_SNAPSHOT_CONTROL`, `LPIB`, `LPIB_TIMER_SNAPSHOT`, `INPUT_STATUS_CONTROL`, and `INFOFRAME`.
- Full endpoint blocks for `AZF0INPUTENDPOINT4`, `AZF0INPUTENDPOINT5`, `AZF0INPUTENDPOINT6`, and `AZF0INPUTENDPOINT7`, each using the same register layout and field names.
- For each complete endpoint block, converter-side constants cover:
  - `INPUT_CONVERTER_PARAMETER_AUDIO_WIDGET_CAPABILITIES`, including channel capability, amplifier/format/processing flags, unsolicited-response capability, connection list, digital/power/LR-swap flags, widget delay, and type.
  - `INPUT_CONVERTER_CONTROL_CONVERTER_FORMAT`, including number of channels, bits per sample, sample divisor/multiple/base rate, and stream type.
  - `INPUT_CONVERTER_CONTROL_CHANNEL_STREAM_ID`, with channel ID and stream ID nibbles.
  - `INPUT_CONVERTER_CONTROL_DIGITAL_CONVERTER`, including `DIGEN`, `V`, `VCFG`, `PRE`, `COPY`, `NON_AUDIO`, `PRO`, `L`, `CC`, and `KEEPALIVE`.
  - `INPUT_CONVERTER_PARAMETER_STREAM_FORMATS` as a full 32-bit capabilities field.
  - `INPUT_CONVERTER_PARAMETER_SUPPORTED_SIZE_RATES`, with rate capabilities in low bits and bit-depth capabilities at bits 16-20.
- For each complete endpoint block, pin-side constants cover:
  - `INPUT_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES` with the same general widget-capability shape as the converter, except without a `FORMAT_OVERRIDE` field in this visible pin definition.
  - `INPUT_PIN_PARAMETER_CAPABILITIES`, including impedance sense, trigger, jack detection, headphone/output/input/balanced I/O, HDMI, VREF control, EAPD, and DP capability flags.
  - `INPUT_PIN_CONTROL_UNSOLICITED_RESPONSE`, with response tag and enable.
  - `INPUT_PIN_CONTROL_RESPONSE_INPUT_PIN_SENSE`, with impedance sense and presence detect.
  - `INPUT_PIN_CONTROL_WIDGET_CONTROL`, with `IN_ENABLE`.
  - `INPUT_PIN_CONTROL_MULTICHANNEL_ENABLE` for multichannel lanes 0-3 and `MULTICHANNEL_ENABLE2` for lanes 4-7. Each lane has enable, mute, and 4-bit channel ID fields.
  - `INPUT_PIN_CONTROL_RESPONSE_HBR`, with HBR capable and HBR enable flags.
  - `INPUT_PIN_CONTROL_CHANNEL_ALLOCATION`, with an 8-bit channel allocation field.
  - `INPUT_PIN_CONTROL_HOT_PLUG_CONTROL`, with clock gating disable, clock-on state, and audio-enabled state.
  - `INPUT_PIN_CONTROL_UNSOLICITED_RESPONSE_FORCE`, with unsolicited-response payload and force bit.
  - `INPUT_PIN_CONTROL_RESPONSE_CONFIGURATION_DEFAULT`, with HD-audio default-configuration fields such as sequence, default association, misc, color, connection type, default device, location, and port connectivity.
  - `INPUT_PIN_CONTROL_LPIB_SNAPSHOT_CONTROL`, `LPIB`, `LPIB_TIMER_SNAPSHOT`, `INPUT_STATUS_CONTROL`, and `INFOFRAME`.

All visible field macros follow the generated convention `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. There are 971 `#define` lines in the requested range: 49 for the endpoint 3 tail and 255 each for endpoints 4, 5, 6, and 7.

## Control Flow

There is no runtime control flow. The only preprocessor control-flow event visible in this chunk is the final `#endif`, which closes the include guard opened near the top of the file as `_dcn_2_0_0_SH_MASK_HEADER`.

At compile time, consumers combine these macros with the paired address/index constants and AMDGPU/DC register access helpers. The intended usage pattern is:

1. Select an endpoint's MMIO index/data pair, such as `mmAZF0INPUTENDPOINT4_AZALIA_F0_CODEC_INPUT_ENDPOINT_INDEX` and `_DATA`.
2. Select an indirect register index, such as `ixAZF0INPUTENDPOINT4_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_INFOFRAME`.
3. Read, compose, or update a 32-bit register value.
4. Use this chunk's `__SHIFT` and `_MASK` macros to isolate or encode individual hardware fields.

## State And Data Model

The state represented by this chunk is hardware register state, not C heap or stack state. Each macro describes a stable bit position inside an Azalia/HD-audio input endpoint indirect register:

- Single-bit flags include capability bits such as `DIGITAL`, `POWER_CONTROL`, `HDMI`, `DP`, hot-plug/audio state, HBR state, unsolicited-response enable/force, and per-lane multichannel enable/mute controls.
- Packed fields include channel IDs, stream IDs, sample format fields, widget type, channel allocation, channel layout, default configuration fields, and infoframe fields.
- Full-width fields include stream formats, LPIB, and LPIB timer snapshot masks with `0xFFFFFFFFL`.
- High-bit state fields use masks such as `PRESENCE_DETECT_MASK` and `INFOFRAME_VALID_MASK` at bit 31, and `AUDIO_ENABLED_MASK` at bit 31.
- The multichannel control registers pack four lanes per register. In `MULTICHANNEL_ENABLE`, lanes 0-3 occupy byte-like groups at bits 0, 8, 16, and 24; in `MULTICHANNEL_ENABLE2`, lanes 4-7 reuse the same layout.

The header itself allocates no memory and mutates no state. Any state change happens in external code that writes endpoint indirect registers using these constants.

## Dependencies

This chunk depends structurally on the rest of `dcn_2_0_0_sh_mask.h` for the copyright/license text, include guard opening, and preceding register-field definitions. It also depends on the paired offset header `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_offset.h`, which defines:

- Endpoint MMIO index/data register pairs for endpoints 4-7 around lines 1658-1685, with base index `2`.
- Indirect register selectors for endpoint 4 around lines 17433-17455 and analogous endpoint 5, 6, and 7 selector blocks immediately afterward.

Direct includes of `dcn/dcn_2_0_0_offset.h` and `dcn/dcn_2_0_0_sh_mask.h` appear in DCN 2.0 AMDGPU/display implementation files such as `display/dmub/src/dmub_dcn20.c`, `display/dc/irq/dcn20/irq_service_dcn20.c`, `display/dc/resource/dcn20/dcn20_resource.c`, `display/dc/clk_mgr/dcn20/dcn20_clk_mgr.c`, `display/dc/gpio/dcn20/hw_factory_dcn20.c`, and `amdgpu/gmc_v10_0.c`.

A targeted search outside generated `*_sh_mask.h` and `*_offset.h` files did not find direct users of the exact endpoint 4-7 macro names from this chunk. They may be unused in this source snapshot, accessed through generated macro tables/prefix indirection, or retained for register coverage across ASIC generations.

## Risks And Edge Cases

- The requested range starts in the middle of the endpoint 3 `UNSOLICITED_RESPONSE_FORCE` register group. The `UNSOLICITED_RESPONSE_PAYLOAD__SHIFT` line is before the chunk, while the payload mask and force field are inside the chunk. A merged report must not treat the endpoint 3 group as complete based on this chunk alone.
- This chunk ends the file. Endpoint 7 is visible through `INFOFRAME`, followed by the include-guard `#endif`; any generated additions after line 68033 would need to stay inside the guard.
- These are generated hardware constants. Hand-editing a shift or mask can silently corrupt low-level display/audio programming, especially where repeated endpoint blocks must remain identical except for the endpoint number prefix.
- Several masks use bit 31 (`0x80000000L`) or full-width `0xFFFFFFFFL` values with a signed long suffix. Consumers should use unsigned-safe register types or existing AMD register helpers to avoid sign-extension or comparison mistakes on platforms where `long` width matters.
- Field values must be normalized before shifting and masking. For example, channel IDs and stream IDs are packed nibbles, default-configuration fields occupy multiple positions, and `CC` in the digital converter uses a multi-bit mask at bits 8-14.
- Endpoint index/data registers are indirect-register windows. Using a field mask with the wrong endpoint's index/data pair or wrong `ix*` selector can address the wrong hardware endpoint even when the bitfield layout looks identical.
- The pin audio widget capabilities omit `FORMAT_OVERRIDE` while the converter capabilities include it. Treating pin and converter capability layouts as fully interchangeable would misalign fields after bit 3.

## Unresolved Cross-Chunk References

- The first part of `AZF0INPUTENDPOINT3_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_UNSOLICITED_RESPONSE_FORCE` is before line 66950, including at least `UNSOLICITED_RESPONSE_PAYLOAD__SHIFT`.
- The complete endpoint 3 converter and pin definitions, including earlier pin-control groups such as multichannel controls, are before this chunk.
- The header guard opening, license block, and all earlier DCN 2.0 display/Azalia register field definitions are before this chunk.
- The paired endpoint MMIO addresses and indirect register selector values are in `dcn_2_0_0_offset.h`, not this shift/mask chunk.
- Any semantic interpretation of HD-audio verbs, unsolicited-response behavior, infoframe payload meaning, or LPIB timing comes from the hardware specification and consumer driver logic outside this generated macro header.
