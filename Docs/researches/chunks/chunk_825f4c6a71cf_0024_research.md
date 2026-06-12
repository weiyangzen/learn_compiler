# Chunk Research: chunk_825f4c6a71cf_0024

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h`
Line range: 56952-59324

## Scope

This chunk is a data-only slice of the generated DCN 3.0.2 shift/mask header. It contains preprocessor constants for HDA/Azalia F0 endpoint codec registers, expressed as `#define` pairs ending in `__SHIFT` and `_MASK`. There are no functions, structs, enums, conditionals, or executable statements in this requested range.

The range starts mid-register in endpoint 1 at `AZF0ENDPOINT1_AZALIA_F0_CODEC_PIN_CONTROL_RESPONSE_CONFIGURATION_DEFAULT`, after the early field shifts for that register were already defined in the previous chunk. It then completes the tail of endpoint 1, fully covers endpoint address blocks 2, 3, 4, and 5, and enters endpoint 6 through the complete `AZF0ENDPOINT6_AZALIA_F0_CODEC_CONVERTER_CONTROL_CONVERTER_FORMAT` field definitions.

## APIs And Data Defined

- The public surface is a set of C preprocessor macros named like `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- This chunk has 2,048 `#define` lines: 1,021 visible shift macros and 1,027 visible mask macros. The imbalance is expected at the chunk boundary because line 56952 starts after several endpoint 1 shift definitions but includes their masks.
- The macros describe bit positions and bit masks for Azalia codec converter, pin, sink-info, multichannel, IEC 60958 channel-status override, LPIB, coding-type, format-change, keepalive, and audio interrupt/status fields.
- Endpoint 2 through endpoint 5 repeat the same register-field layout with only the `AZF0ENDPOINT<N>` prefix changed. Endpoint 1 is only the tail of that layout, and endpoint 6 is only the beginning of it.
- Major converter register groups include `CODEC_CONVERTER_PARAMETER_AUDIO_WIDGET_CAPABILITIES`, `CODEC_CONVERTER_CONTROL_CONVERTER_FORMAT`, `CHANNEL_STREAM_ID`, `DIGITAL_CONVERTER`, stream formats, supported size/rates, stripe control, ramp rate, GTC embedding, and GTC counter delta/min/max.
- Major pin register groups include pin audio-widget capabilities, pin capabilities, unsolicited response, pin sense, widget control, speaker/channel allocation, audio descriptors 0-13, multichannel enable/control, lipsync, HBR, sink info 0-8, hot-plug control, forced unsolicited response, configuration default, LPIB snapshots, coding type, format changed, wireless display identification, remote keepalive, and audio enabled/disabled/format-change interrupt status.
- IEC 60958 channel-status override groups `PIN_CONTROL_CODEC_CS_OVERRIDE_0` through `_8` define fields for mode, source number, clock accuracy, word length, sampling frequency, original sampling frequency, sampling-frequency coefficient, MPEG surround, CGMS-A, and channel numbers.

## Control Flow

There is no runtime control flow in this chunk. The only "flow" is compile-time token substitution:

1. A DCN 3.0.2 implementation includes this generated header with its matching offset header.
2. Register table macros paste register and field tokens into names such as `AZF0ENDPOINT0_AZALIA_F0_CODEC_ENDPOINT_INDEX__AZALIA_ENDPOINT_REG_INDEX_MASK`.
3. The resulting numeric constants populate shift/mask structures or are used by register update helpers.
4. Driver code later combines a register offset, a field mask, and a shift value to read, write, or update the appropriate MMIO field.

For this particular DCN 3.0.2 resource path, `dcn302_resource.c` includes both `dcn_3_0_2_offset.h` and `dcn_3_0_2_sh_mask.h`, then builds `audio_shift` and `audio_mask` through `DCE120_AUD_COMMON_MASK_SH_LIST`. That visible consumer only token-pastes common Azalia endpoint index/data fields and other shared audio fields; the detailed endpoint codec field macros in this chunk are broader generated API data available to other token-pasting consumers and related ASIC variants.

## State And Data Effects

- The chunk itself has no mutable program state and performs no IO.
- The constants describe hardware bitfield layout for Azalia F0 codec endpoint state. Consumers can use them to manipulate audio stream format, channel mapping, digital-converter flags, sink capabilities/identity, hot-plug audio status, keepalive support, LPIB snapshots, and endpoint interrupt status.
- `__SHIFT` values encode right-shift counts for field extraction or left-shift counts for field construction.
- `_MASK` values encode the bit lanes valid for each field. Many fields are single-bit enables/status flags, while descriptor, sink, LPIB, GTC delta, and association fields use byte, word, or full 32-bit masks.
- Endpoint instance number is encoded in the macro name, not the value. Copying a field value between endpoint prefixes may look numerically harmless but changes which generated register symbol a token-pasting consumer resolves.

## Dependencies

- Direct include dependency for DCN 3.0.2 display resources: `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn302/dcn302_resource.c`.
- Matching offset dependency: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_offset.h`, which provides the `mm...` register offsets and `*_BASE_IDX` selectors corresponding to this field header.
- Consumer macro patterns include `SF(reg_name, field_name, post_fix)` for field masks/shifts and `SR`/`SRI` for register offsets. These rely on exact macro spelling and token concatenation.
- Audio consumers are shaped by headers such as `sources/linux/drivers/gpu/drm/amd/display/dc/dce/dce_audio.h`, where common audio register and mask/shift lists are defined.
- Register access ultimately depends on AMD DC MMIO helpers and generated register tables outside this chunk; this header only supplies numeric bitfield constants.

## Risks And Invariants

- Generated-register-map fidelity is the main invariant. A wrong shift or mask can silently read or write the wrong field inside an audio endpoint register.
- The field-pair convention matters: most semantic fields need both a shift and a mask. Chunk-local pair checks produce false positives at boundaries because this range starts after some endpoint 1 shifts and ends before the rest of endpoint 6.
- Macro names are part of the API. Token-pasting consumers depend on the exact endpoint prefix, register token, field token, and `__SHIFT`/`_MASK` suffix form.
- Endpoint 2-5 repetition is intentional. A deduplication or refactor that removes per-endpoint macro names would break generated consumers even if numeric masks are identical.
- Several fields use full-width masks such as `0xFFFFFFFFL`; consumers must preserve the unsigned/register-width interpretation expected by MMIO update helpers.
- The chunk contains hardware contract data, not validation logic. It cannot prove that a field is safe to write, whether it is read-only, write-one-to-clear, sticky, or side-effecting.
- Manual edits are high risk because most errors compile cleanly and become hardware behavior bugs in audio enumeration, format programming, sink reporting, or interrupt handling.

## Unresolved Cross-Chunk References

- Lines before 56952 contain the beginning of `AZF0ENDPOINT1_AZALIA_F0_CODEC_PIN_CONTROL_RESPONSE_CONFIGURATION_DEFAULT`, including the missing shift macros for `SEQUENCE`, `DEFAULT_ASSOCIATION`, `MISC`, `COLOR`, `CONNECTION_TYPE`, and `DEFAULT_DEVICE`.
- Lines after 59324 contain the rest of endpoint 6, including channel stream ID, digital converter, pin controls, descriptors, sink info, status, and interrupt fields.
- Endpoint 0 and other earlier Azalia/global audio register field definitions are outside this requested range.
- The corresponding `mmAZF0ENDPOINT<N>...` offsets and base indexes are in the offset header, not this chunk.
- The actual register read/write paths, audio object methods, and any use of endpoint codec index/data indirection are outside this generated macro slice.
