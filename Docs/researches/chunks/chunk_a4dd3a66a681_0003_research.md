# Chunk Research: chunk_a4dd3a66a681_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`
Line range: 5541-7889

## Scope

This chunk is a generated DCN 4.2.0 register shift/mask header slice for HDA/Azalia display audio endpoint registers. It contains C preprocessor constants only: `*_SHIFT` constants for bit positions and `*_MASK` constants for extracting or updating fields within MMIO register values.

The range starts inside the `AZF0ENDPOINT4` output endpoint's pin-control block, covers complete output endpoint blocks `AZF0ENDPOINT5`, `AZF0ENDPOINT6`, and `AZF0ENDPOINT7`, covers complete input endpoint block `AZF0INPUTENDPOINT0`, and ends at the beginning of `AZF0INPUTENDPOINT1` after its channel-allocation field. It does not open or close the file-level include guard and is not a standalone compilable header fragment.

## APIs And Data Defined

- The public surface is a set of macros named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- The visible prefixes are `AZF0ENDPOINT4`, `AZF0ENDPOINT5`, `AZF0ENDPOINT6`, `AZF0ENDPOINT7`, `AZF0INPUTENDPOINT0`, and `AZF0INPUTENDPOINT1`.
- The chunk contains 2,045 `#define` lines. By visible prefix, the split is 212 for `AZF0ENDPOINT4`, 472 each for `AZF0ENDPOINT5`, `AZF0ENDPOINT6`, and `AZF0ENDPOINT7`, 234 for `AZF0INPUTENDPOINT0`, and 183 for `AZF0INPUTENDPOINT1`.
- Output endpoint definitions cover converter debug, audio widget capabilities, converter format, channel/stream ID, digital converter status bits, supported stream formats and sample rates, stripe/ramp controls, pin capabilities, unsolicited response control, pin sense, widget control, channel speaker mapping, ACP data, audio descriptors 0-13, multichannel enable maps, lipsync, HBR, sink info, hotplug, configuration defaults, IEC 60958 channel-status override registers, association info, LPIB snapshots, coding type, format changed status, wireless display identification, remote keepalive, audio enable/status interrupts, and endpoint fine-grain clock-gating reporting disable.
- Input endpoint definitions cover the input converter equivalent of debug/capability/format/channel-stream/digital converter/stream format/sample-rate fields plus input pin capability, input pin sense, input widget enable, multichannel input maps, HBR, channel allocation, hotplug, unsolicited response force, configuration defaults, LPIB snapshots, input activity/status control, and input infoframe fields.
- Numeric masks are mostly 32-bit register masks with `L` suffixes. Common full-register fields use `0xFFFFFFFFL`; single-bit flags use masks such as `0x00000001L`, `0x00000010L`, or `0x80000000L`; packed multichannel fields use nibble-aligned masks such as `0x000000F0L`, `0x00F00000L`, and `0xF0000000L`.

## Control Flow

There is no runtime control flow in this chunk. The macros become compile-time metadata for register read, write, and update helpers elsewhere in the AMD display driver.

The consuming flow is indirect:

1. DCN 4.2.0 display or audio code includes this `dcn_4_2_0_sh_mask.h` header together with the matching offset/base-address headers.
2. Register-table macros paste register and field names into `*_SHIFT` and `*_MASK` names.
3. MMIO helper code reads a register value, clears bits with the field mask, shifts a value by the field shift, and writes the updated value back.
4. Hardware state changes occur only in the consuming register-access code, not in this header.

## State And Data Effects

- This chunk declares immutable preprocessor constants and has no storage, functions, side effects, or mutable state.
- Consumers can use these fields to affect Azalia endpoint state: audio converter enable/status, stream/channel assignment, sample format, IEC 60958 channel status overrides, pin presence and unsolicited responses, HBR and multichannel audio configuration, EDID/sink-description derived metadata, LPIB position snapshots, hotplug/audio-enabled status, and audio interrupt status/masks.
- The repeated endpoint blocks imply per-endpoint hardware state. A macro for endpoint 5 is not interchangeable with the same field name under endpoint 6 or 7, even when masks and shifts are numerically identical.
- Input endpoint fields differ from output endpoint fields in naming and exposed controls: input endpoints use `CODEC_INPUT_*`, `INPUT_PIN_*`, input activity/status, and infoframe fields, while output endpoints expose audio descriptor, sink info, speaker/channel, ACP data, and IEC 60958 override fields.

## Dependencies

- This header depends on C preprocessor inclusion and exact token names; no C types or functions are declared here.
- It is paired with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_offset.h`, which supplies the corresponding register offsets and base-index metadata.
- It is part of the DCN 4.2.0 ASIC register contract under `drivers/gpu/drm/amd/include/asic_reg/dcn`; generated register-table code in AMD display uses these names via token pasting.
- Runtime use depends on AMDGPU/DC MMIO helpers and register-update macros that combine offset constants, mask constants, and shift constants.
- Field semantics are inherited from the HDA/Azalia and AMD DCN hardware register specifications; this chunk only encodes bit layout.

## Risks And Invariants

- The central invariant is exact generated bit layout. Any manual change to a shift or mask can make consumers read or write the wrong bits while still compiling.
- Endpoint instance prefixes are part of the API. Copying an `AZF0ENDPOINT5` macro into an endpoint 6 or 7 table would target the wrong symbolic register even if the field mask is identical.
- Shift/mask pairs must stay consistent. For example, a mask occupying bits 8-15 must match a shift of `0x8`; mismatches will corrupt packed fields.
- Many blocks are intentionally repetitive. Duplicate masks across endpoint instances are expected and should not be treated as dead code or accidental duplication.
- Several fields cover high bits, including `AUDIO_ENABLED`, `PRESENCE_DETECT`, and `INFOFRAME_VALID` at bit `0x1f`; consumers must use unsigned-width-safe operations when shifting and masking.
- Full-register masks such as `0xFFFFFFFFL` rely on consumer code handling the literal type correctly on the target compiler and architecture.
- The chunk begins and ends mid-address-block, so local completeness checks must account for cross-chunk continuation.

## Unresolved Cross-Chunk References

- Lines before 5541 contain the beginning of `AZF0ENDPOINT4`, including its converter, pin capability, audio descriptor, and the shift half of `AZF0ENDPOINT4_AZALIA_F0_CODEC_PIN_CONTROL_MULTICHANNEL_ENABLE`; this chunk starts at that register's mask definitions.
- Lines after 7889 continue `AZF0INPUTENDPOINT1` with hotplug-control masks and the rest of its input pin-control registers, then likely later input endpoint instances and the file closing guard.
- The matching offset definitions for these symbolic registers are outside this chunk in `dcn_4_2_0_offset.h`.
- The consuming DCN 4.2.0 audio/resource code that decides when to program these fields is outside this header.
- The generated source database or script that produced the masks and shifts is not visible here, so this chunk cannot independently verify whether the encoded bit positions match the hardware specification.
