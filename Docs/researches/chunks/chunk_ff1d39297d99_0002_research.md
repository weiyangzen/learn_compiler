# Chunk Research: chunk_ff1d39297d99_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h`
Line range: 2217-4417

## Scope

This chunk is a generated AMD DCN 3.5.1 ASIC register shift/mask header segment. It contains only C preprocessor `#define` constants for Azalia/HDA-style audio endpoint bitfields: no functions, structs, enums, control statements, storage definitions, or inline helpers appear in this range.

The visible range starts in the middle of `AZF0ENDPOINT3` IEC 60958 channel-status override definitions, covers complete repeated output endpoint blocks for `AZF0ENDPOINT4` through `AZF0ENDPOINT7`, then starts input endpoint definitions for `AZF0INPUTENDPOINT0` and the first register of `AZF0INPUTENDPOINT1`.

## APIs And Exported Surface

- The public API surface is the macro set itself. Each register field is exported as paired `__SHIFT` and `_MASK` constants, for example `...__NUMBER_OF_CHANNELS__SHIFT` with `...__NUMBER_OF_CHANNELS_MASK`.
- Output endpoint macro prefixes visible here are `AZF0ENDPOINT3`, `AZF0ENDPOINT4`, `AZF0ENDPOINT5`, `AZF0ENDPOINT6`, and `AZF0ENDPOINT7`. Endpoint 3 is partial in this chunk; endpoints 4-7 are complete repeated blocks within this range.
- Input endpoint prefixes visible here are `AZF0INPUTENDPOINT0` and `AZF0INPUTENDPOINT1`. Input endpoint 0 is mostly complete for converter and pin control fields visible in this chunk; input endpoint 1 begins at `CODEC_INPUT_CONVERTER_PARAMETER_AUDIO_WIDGET_CAPABILITIES` and continues after the chunk.
- The macros describe hardware bit positions and masks for HDA/Azalia concepts: converter widget capabilities, converter format, channel/stream IDs, digital converter controls, supported formats/rates, GTC embedding and delta counters, pin widget and pin capabilities, unsolicited response controls, pin sense, widget enable controls, speaker/channel allocation, audio descriptors, multichannel enables, lipsync/HBR responses, sink information, hotplug/audio-enabled state, IEC 60958 channel-status overrides, LPIB snapshots, format-change interrupts, and input infoframe state.
- Consumers pair these `_sh_mask.h` constants with same-generation offset macros from `dcn_3_5_1_offset.h`; direct include sites visible elsewhere in the tree include DCN 3.5.1 DMUB, IRQ service, and resource setup code.

## Register Families In This Chunk

- `AZF0ENDPOINT3` lines 2217-2283 finish output endpoint 3 channel-status override and status/interrupt fields: IEC 60958 channel numbers, association info, digital output status, LPIB snapshot/LPIB/timer snapshot, coding type, format-changed status, wireless display identification, remote keepalive, audio enable status, and audio enabled/disabled/format-changed interrupt status.
- `AZF0ENDPOINT4` lines 2284-2753 define a full output endpoint block. It starts with converter widget capabilities and format/stream controls, continues through pin widget capabilities and HDMI/DP pin controls, then ends with audio enable and interrupt status registers.
- `AZF0ENDPOINT5` lines 2754-3223 repeat the same output endpoint schema as endpoint 4 with endpoint-local macro names.
- `AZF0ENDPOINT6` lines 3224-3693 repeat the same output endpoint schema as endpoint 4 with endpoint-local macro names.
- `AZF0ENDPOINT7` lines 3694-4163 repeat the same output endpoint schema as endpoint 4 with endpoint-local macro names.
- `AZF0INPUTENDPOINT0` lines 4164-4395 define input converter and input pin fields. The input block differs from output endpoints by using input converter/pin names, input pin sense with `PRESENCE_DETECT`, `IN_ENABLE` widget control, input-side multichannel enable fields, input channel allocation, input status/control, and an input infoframe register.
- `AZF0INPUTENDPOINT1` lines 4396-4417 begin the next input endpoint at the converter audio widget capabilities register. The register is partial in this chunk and lacks its remaining masks after `UNSOLICITED_RESPONSE_CAPABILITY_MASK`.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time behavior is macro substitution by the C preprocessor. Driver code that includes this header can use the constants to assemble, mask, test, or shift register values, typically alongside register offsets and read/write helpers from the AMD display stack.

The apparent flow is generated ordering: each endpoint block lists register fields in hardware-register order, with all `__SHIFT` defines for a register followed by corresponding `_MASK` defines. Repeated endpoint blocks are mechanically parallel, which lets shared code address the same field layout across endpoints by selecting the endpoint-specific register offset and mask names.

## State And Data Effects

- This chunk defines no writable state and performs no I/O.
- The constants encode hardware state layout. A wrong value changes how downstream code interprets or programs DCN 3.5.1 audio endpoint registers.
- Common single-bit state fields include enable/status flags such as `DIGEN`, `OUTPUT_ACTIVE`, `AUDIO_ENABLED`, `FORMAT_CHANGED`, `REMOTE_KEEP_ALIVE_ENABLE`, `HBR_ENABLE`, hotplug `CLOCK_GATING_DISABLE`, and unsolicited-response enable/force bits.
- Multi-bit state fields include audio format attributes, channel IDs, stream IDs, channel allocation, speaker allocation, sample rates, bit-depth capabilities, sink IDs/descriptions, LPIB values, GTC deltas, IEC 60958 channel-status fields, and audio descriptor bytes.
- Full-register masks such as `0xFFFFFFFFL` mark fields where the whole 32-bit register is treated as a single value, including stream formats, association info, LPIB, timer snapshot, port IDs, and GTC delta registers.

## Dependencies

- This header depends on the C preprocessor and on include ordering that brings it into the AMDGPU DCN 3.5.1 display build where the matching offset header is available.
- Semantic correctness depends on the DCN 3.5.1 hardware register specification or the generator that emitted this file. The chunk itself provides no validation logic.
- The macro naming contract depends on AMD display register helper conventions: consumers commonly derive field operations from names ending in `__SHIFT` and `_MASK`.
- The values are closely coupled to `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_offset.h`; masks without matching offsets cannot identify the register address.
- Similar macro layouts exist in other DCN/DCE generation headers, indicating that this file participates in a generated family of ASIC register definitions rather than a hand-written API.

## Risks And Failure Modes

- Manual edits are high-risk because the file is generated, very repetitive, and hardware-coupled. A one-character mask or shift error can silently corrupt register programming.
- Endpoint repetition is easy to misread. Endpoint-local names are identical except for prefixes such as `AZF0ENDPOINT4` versus `AZF0ENDPOINT5`; copying a macro from the wrong endpoint can target the wrong register instance.
- Some register blocks are only partial in this chunk. Endpoint 3 starts mid-register family and input endpoint 1 ends mid-register family, so a per-file analysis must merge neighboring chunks before declaring complete endpoint coverage.
- Masks use `L`-suffixed constants. This matches existing kernel-style generated headers, but consumers must still handle signedness and width carefully when combining masks such as `0x80000000L` or `0xFFFFFFFFL`.
- The macros do not encode access semantics. Read-only, write-only, write-one-to-clear, sticky interrupt, or side-effect behavior must be known from the hardware spec or higher-level driver code.
- Interrupt/status fields visible here have separate flag, mask-enable, and type bits. Misusing a `_MASK` constant as a writable clear value, or confusing a field named `..._MASK` with the generated bitmask suffix, could create subtle IRQ behavior bugs.

## Unresolved Cross-Chunk References

- Lines before 2217 are needed to complete `AZF0ENDPOINT3_AZALIA_F0_PIN_CONTROL_CODEC_CS_OVERRIDE_4`, the earlier endpoint 3 converter/pin fields, and output endpoints 0-2.
- Lines after 4417 are needed to complete `AZF0INPUTENDPOINT1_AZALIA_F0_CODEC_INPUT_CONVERTER_PARAMETER_AUDIO_WIDGET_CAPABILITIES` and the rest of input endpoint 1.
- The include guard, file-level comments, generator provenance, and any trailing declarations or guard close are outside this chunk.
- The matching register addresses are in `dcn_3_5_1_offset.h`, not in this chunk. Consumers require both offset and mask headers to perform actual register access.
- Actual read/write call sites and higher-level audio endpoint policy are outside this header chunk; this segment only exposes field layout constants.
