# Chunk Research: chunk_1d0925fd08ed_0026

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`  
Line range: 61516-61940

## Scope

This chunk is the tail of the generated DCN 3.6.0 ASIC register shift/mask header. It contains only preprocessor constants: no functions, structs, enums, executable statements, or storage definitions are introduced. The visible API surface is a set of `#define` names that encode bit positions (`__SHIFT`) and bit masks (`_MASK`) for Azalia F0 codec input endpoint register fields.

The chunk starts in the middle of the `AZF0INPUTENDPOINT6` input-pin audio-widget-capability block, completes the rest of endpoint 6 input-pin register field macros, defines the full visible `AZF0INPUTENDPOINT7` input converter/input pin field mask set, and closes the file's include guard with `#endif`.

## APIs And Constants

All exported names are C preprocessor macros consumed by other AMDGPU/DCN code that builds register values or extracts fields. Naming follows the generated register convention:

- `AZF0INPUTENDPOINT<n>_<REGISTER>__FIELD__SHIFT` gives the field lsb position.
- `AZF0INPUTENDPOINT<n>_<REGISTER>__FIELD_MASK` gives the field mask as a long integer literal.

Endpoint 6 content in this chunk:

- Completes `AZF0INPUTENDPOINT6_AZALIA_F0_CODEC_INPUT_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES` masks for input/output amplifier presence, amplifier override, stripe, processing-widget, unsolicited response capability, connection list, digital, power control, LR swap, delay, and type.
- Defines endpoint 6 input-pin parameter capability fields: impedance sense, trigger required, jack detection, headphone drive, output/input capable, balanced I/O pins, HDMI, VREF control, EAPD capable, and DP.
- Defines endpoint 6 input-pin controls for unsolicited response, input pin sense, widget input enable, multichannel enable groups 0-3 and 4-7, HBR capability/enable, channel allocation, hot-plug control, forced unsolicited response, default configuration response, LPIB snapshot/position/timer snapshot, input status, and infoframe state.

Endpoint 7 content in this chunk begins at the `azf0inputendpoint7_inputendpointind` address block and includes:

- Input converter audio widget capabilities, including format override in addition to the common widget capability bits.
- Input converter format selection fields: number of channels, bits per sample, sample base divisor/multiple/rate, and stream type.
- Converter channel/stream ID fields.
- Digital converter control bits: `DIGEN`, validity/configuration/pre-emphasis/copy/non-audio/professional/level fields, channel status `CC`, and keepalive.
- Stream format and supported size/rate parameter masks.
- Input pin audio widget capabilities and pin capabilities.
- Input pin control fields mirroring endpoint 6 for unsolicited responses, pin sense, widget control, multichannel routing, HBR, channel allocation, hot-plug/audio enable, forced unsolicited responses, default configuration, LPIB, input status, and infoframe data.

The final `#endif` closes the include guard opened earlier in the file.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time flow effect is the closing preprocessor directive at line 61940. All other lines are unconditional macro definitions within the header's surrounding include guard.

Consumers supply control flow externally by using these constants with register read/write helpers, bitfield packing helpers, or direct masking/shifting. This chunk does not define those helper APIs.

## State And Data Model

The represented state is hardware register bit layout, not C-owned memory:

- Endpoint 6 and endpoint 7 model separate Azalia F0 codec input endpoints.
- Each register field is represented by a pair of constants for extraction or construction.
- Multichannel enable registers pack four channels per register. `MULTICHANNEL_ENABLE` covers channels 0-3 and `MULTICHANNEL_ENABLE2` covers channels 4-7, with enable, mute, and 4-bit channel-id fields repeated every byte.
- Several masks intentionally cover full 32-bit values, such as stream formats, LPIB, and LPIB timer snapshots.
- High-bit fields such as presence detect, audio enabled, and infoframe valid use `0x80000000L`, so users must preserve unsigned/width expectations when performing arithmetic or comparisons.

No mutable state, initialization order, locking, or lifetime rules exist in this header chunk.

## Dependencies

Visible dependencies are implicit:

- The macros depend on the register-address and register-name definitions in other generated ASIC headers, likely neighboring `dcn_3_6_0_*` files and earlier sections of this same header.
- The naming contract depends on AMDGPU/DCN register access code that knows how to combine register addresses with these mask/shift constants.
- The values are hardware-spec generated constants for DCN 3.6.0 Azalia audio input endpoint blocks; correctness depends on the upstream register database rather than local handwritten logic.

This chunk itself includes no headers and refers to no C symbols outside its macro names.

## Risks

- Because this is generated register metadata, a single incorrect mask or shift silently corrupts hardware register programming or field decoding. There is no type checking around the macros.
- The chunk starts mid-block for endpoint 6, so endpoint 6 audio-widget-capability shifts and the first mask in that block are defined in the previous chunk. A merged report must join those definitions before treating endpoint 6 coverage as complete.
- The endpoint 6 and endpoint 7 blocks are highly repetitive. Copy/paste or generator drift can create endpoint-specific mismatches that are hard to notice by review.
- The `L` suffix and masks touching bit 31 can have signedness-sensitive behavior if consumers use signed `long` or compare after integer promotion on unusual ABIs. Kernel code normally uses fixed-width or unsigned register types, but the macro literals themselves do not enforce that.
- The closing `#endif` means any generated append after this chunk would be outside the include guard unless the guard structure is intentionally reopened elsewhere.

## Unresolved Cross-Chunk References

- The include guard name and opening preprocessor directives are outside this chunk.
- Endpoint 6 input converter definitions and the opening part of `AZF0INPUTENDPOINT6_AZALIA_F0_CODEC_INPUT_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES` are in earlier chunks.
- Register address macros corresponding to these shift/mask macros are outside this chunk, probably earlier in this file or in a companion offset/header file.
- Actual call sites that read/write these Azalia endpoint registers are outside this header and are needed to determine which fields are actively used by the driver.
