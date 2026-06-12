# Chunk Research: chunk_78f2a7fcd594_0022

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_sh_mask.h`
Line range: 51911-53361

## Scope

This chunk is the final slice of the generated DCN 3.0.1 shift/mask header for AMD display audio input endpoint indexed registers. It starts in the middle of the `AZF0INPUTENDPOINT2_AZALIA_F0_CODEC_INPUT_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES` mask group, then covers the remaining input-endpoint-2 pin groups and full duplicated groups for input endpoints 3 through 7. The chunk ends at the file's closing `#endif` for `_dcn_3_0_1_SH_MASK_HEADER`.

The visible register families are under the `azf0inputendpoint*_inputendpointind` address blocks. They describe HDA/Azalia codec input converter and input pin fields as preprocessor constants, not executable code.

## APIs And Data Defined

- Defines 1,302 preprocessor constants: 648 `__SHIFT` values and 654 `_MASK` values.
- Endpoint coverage:
  - `AZF0INPUTENDPOINT2`: 142 visible constants, starting mid-way through input pin audio-widget-capability masks and continuing through the endpoint-2 pin control/status groups.
  - `AZF0INPUTENDPOINT3` through `AZF0INPUTENDPOINT7`: 232 constants each, with complete converter parameter/control groups and input pin parameter/control groups.
- For each full endpoint 3-7 block, the converter-side groups include:
  - `INPUT_CONVERTER_PARAMETER_AUDIO_WIDGET_CAPABILITIES`
  - `INPUT_CONVERTER_CONTROL_CONVERTER_FORMAT`
  - `INPUT_CONVERTER_CONTROL_CHANNEL_STREAM_ID`
  - `INPUT_CONVERTER_CONTROL_DIGITAL_CONVERTER`
  - `INPUT_CONVERTER_PARAMETER_STREAM_FORMATS`
  - `INPUT_CONVERTER_PARAMETER_SUPPORTED_SIZE_RATES`
- For each endpoint 2-7 pin-side block, the input pin groups include:
  - `INPUT_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES`
  - `INPUT_PIN_PARAMETER_CAPABILITIES`
  - `INPUT_PIN_CONTROL_UNSOLICITED_RESPONSE`
  - `INPUT_PIN_CONTROL_RESPONSE_INPUT_PIN_SENSE`
  - `INPUT_PIN_CONTROL_WIDGET_CONTROL`
  - `INPUT_PIN_CONTROL_MULTICHANNEL_ENABLE`
  - `INPUT_PIN_CONTROL_MULTICHANNEL_ENABLE2`
  - `INPUT_PIN_CONTROL_RESPONSE_HBR`
  - `INPUT_PIN_CONTROL_CHANNEL_ALLOCATION`
  - `INPUT_PIN_CONTROL_HOT_PLUG_CONTROL`
  - `INPUT_PIN_CONTROL_UNSOLICITED_RESPONSE_FORCE`
  - `INPUT_PIN_CONTROL_RESPONSE_CONFIGURATION_DEFAULT`
  - `INPUT_PIN_CONTROL_LPIB_SNAPSHOT_CONTROL`
  - `INPUT_PIN_CONTROL_LPIB`
  - `INPUT_PIN_CONTROL_LPIB_TIMER_SNAPSHOT`
  - `INPUT_PIN_CONTROL_INPUT_STATUS_CONTROL`
  - `INPUT_PIN_CONTROL_INFOFRAME`

## Control Flow

There is no runtime control flow in this chunk. It is a macro-only hardware register description.

The compile-time data flow is through inclusion of `dcn_3_0_1_sh_mask.h` by DCN 3.0.1 display code, notably `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn301.c` and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn301/dcn301_resource.c`. Call sites can combine these field macros with register access helpers and the companion address/index macros from `dcn_3_0_1_offset.h` to compose, mask, shift, read, or write hardware register fields.

## State And Data Effects

- This chunk declares constants only; it allocates no storage and mutates no state.
- The constants describe bit positions and masks for HDA/Azalia input converter and input pin state: converter format, channel/stream IDs, digital converter control bits, stream formats, supported sizes/rates, pin capabilities, unsolicited response settings, input pin sense, widget input enable, multichannel enable/mute/channel IDs, HBR capability/enable, channel allocation, hot-plug/audio-enable state, LPIB snapshots, input activity/status, and audio infoframe fields.
- Hardware state effects occur only in consumers that use these macros to access indexed endpoint registers. The visible chunk itself does not show those consumers or any read/modify/write sequencing.

## Dependencies

- The macros depend on the enclosing include guard opened near the top of the file: `_dcn_3_0_1_SH_MASK_HEADER`.
- These field definitions are paired with address and indexed-register IDs in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_offset.h`; for example, `ixAZF0INPUTENDPOINT2_AZALIA_F0_CODEC_INPUT_CONVERTER_PARAMETER_AUDIO_WIDGET_CAPABILITIES` through `ixAZF0INPUTENDPOINT7_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_INFOFRAME` are the companion index constants.
- The endpoint register access path also depends on the `mmAZF0INPUTENDPOINT*_AZALIA_F0_CODEC_INPUT_ENDPOINT_INDEX` and `..._DATA` MMIO address macros outside this chunk.
- Consumers need the broader AMDGPU/DC display register helper macros that know how to apply `__SHIFT` and `_MASK` definitions. Those helper macros are not in this source range.

## Risks And Invariants

- The line range starts inside a macro group. The first visible lines are masks for endpoint 2 input pin audio-widget capabilities; the corresponding group comment and shift definitions begin before line 51911.
- Endpoint 3-7 blocks are mechanically duplicated. Any change to one endpoint's field layout should be checked against the sibling endpoint blocks and the generated source of truth.
- Mask and shift pairs must stay consistent. A wrong shift, mask width, or copied endpoint prefix would silently target the wrong hardware field in register helper code.
- Several masks cover multi-bit fields, including channel IDs, channel allocation, supported rates/bits, configuration default fields, LPIB values, and infoframe bytes. Callers must still range-limit values before shifting into these masks.
- The constants use long-suffixed hexadecimal literals. Formatting or generator changes should preserve literal widths and suffixes expected by C preprocessor/register helper expressions.
- The final `#endif` at line 53361 closes the whole header, not just this endpoint section. Automated chunk processing must not treat it as belonging only to endpoint 7.

## Unresolved Cross-Chunk References

- The opening copyright, include guard, and earlier register groups are before this chunk.
- Endpoint 2 converter definitions and the beginning of endpoint 2 `INPUT_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES` are before line 51911.
- The register offset/index definitions used with these shift/mask macros are in `dcn_3_0_1_offset.h`, outside this chunk.
- The generated register-spec source, if any, is not visible here, so field semantics beyond names, shifts, and masks must be confirmed against hardware documentation or generator inputs.
- Actual read/write call sites and sequencing constraints for these audio endpoint registers are outside this chunk.
