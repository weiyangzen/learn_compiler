# Chunk Research: chunk_6ce8cbc1d28c_0028

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`  
Line range: 66714-69080

## Scope

This chunk is a generated register field shift/mask section for AMD DCN 3.0 Azalia audio codec endpoint registers. It contains preprocessor exports only: 2045 `#define` entries in the requested range, split into 1027 `__SHIFT` constants and 1018 `_MASK` constants. There are no C functions, structs, enums, storage definitions, branches, loops, or include directives in this range.

The visible endpoint coverage is:

- Tail of `AZF0ENDPOINT3`, beginning inside `PIN_CONTROL_CODEC_CS_OVERRIDE_6` and continuing through endpoint 3 audio interrupt status fields.
- Complete repeated output endpoint blocks for `AZF0ENDPOINT4`, `AZF0ENDPOINT5`, `AZF0ENDPOINT6`, and `AZF0ENDPOINT7`.
- Beginning of `AZF0INPUTENDPOINT0`, through `CODEC_INPUT_PIN_PARAMETER_CAPABILITIES__EAPD_CAPABLE__SHIFT`.

## APIs and Exports

The API surface is the macro namespace consumed by register access helpers elsewhere in the AMDGPU/DCN driver. Each register field is exported as a pair of constants:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset.
- `<REGISTER>__<FIELD>_MASK` gives the already-positioned bit mask.

The macros are grouped by generated comments naming the register, for example `AZF0ENDPOINT4_AZALIA_F0_CODEC_CONVERTER_CONTROL_CONVERTER_FORMAT`, followed by fields such as `NUMBER_OF_CHANNELS`, `BITS_PER_SAMPLE`, `SAMPLE_BASE_DIVISOR`, `SAMPLE_BASE_MULTIPLE`, `SAMPLE_BASE_RATE`, and `STREAM_TYPE`. Multi-bit fields use masks such as `0x0000000FL`, `0x00000070L`, or wider 32-bit masks; single-bit flags use one-bit masks matching their shifts.

Major exported register families in the complete output endpoint blocks include:

- Converter capability/control registers: audio widget capabilities, converter format, channel/stream ID, digital converter flags, supported stream formats, supported size/rates, stripe control, ramp rate, and GTC embedding/counter-delta registers.
- Pin capability/control registers: pin audio widget capabilities, pin capabilities, unsolicited response, pin sense, widget control, channel speaker map, audio descriptors 0 through 13, multichannel enable and enable2, lipsync/HBR responses, sink info 0 through 8, hot plug control, unsolicited response force, default configuration, multichannel mode, IEC 60958 channel-status override registers 0 through 8, association info, output status, LPIB snapshot/control values, coding type, format-changed status, wireless display identification, remote keepalive, audio enable status, and audio enabled/disabled/format-changed interrupt status.
- Input endpoint 0 begins a parallel input-converter namespace with input converter audio widget capabilities, input converter format, input channel/stream ID, input digital converter flags, stream formats, supported size/rates, input pin audio widget capabilities, and the first input pin capability shifts.

## Control Flow

There is no executable control flow in this chunk. Compile-time behavior is direct macro substitution by the C preprocessor. Runtime control flow is introduced only by external driver code that includes this header and uses these constants in register read-modify-write operations or bitfield extraction.

The local organization is data-table-like and repetitive. The endpoint 4 through 7 output blocks follow the same sequence of register comments and field macros, differing primarily in the endpoint prefix. This suggests the chunk was generated from hardware register descriptions rather than manually authored logic.

## State and Data Semantics

This chunk does not allocate or mutate software state. It describes hardware register bit layout for several Azalia codec endpoint instances:

- Audio format state: channel count, sample size, sample rate/divisor/multiple, stream type, stream/channel IDs, coding type, format-changed flags, change reasons, and responses.
- Digital audio state: DIGEN, validity, VCFG, preemphasis, copyright, non-audio/professional mode, level, category code, keepalive, and IEC 60958 channel-status override fields.
- Sink/output state: audio descriptors, speaker allocation, sink info, hot plug controls, lipsync, HBR, multichannel settings, wireless display identification, remote keepalive, output-active status, and audio enable/disable interrupt flags.
- Timing/counter state: LPIB snapshot lock, cyclic buffer wrap count, LPIB value, LPIB timer snapshot, presentation-time embedding controls, and GTC counter delta/min/max values.

Because masks are already shifted into register position, consumers must combine them with the matching `__SHIFT` from the same endpoint/register/field tuple. Reusing a mask with a field from another register can compile cleanly but address the wrong bits semantically.

## Dependencies

This range depends on the surrounding generated header contract:

- Register address macros for the same `AZF0ENDPOINT*` and `AZF0INPUTENDPOINT0` names are expected elsewhere, likely in the paired offset/header files for DCN 3.0. This chunk only provides field shifts and masks.
- External AMDGPU/DCN code likely uses these constants through common macros such as field get/set helpers that expect the `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` naming convention.
- The hardware contract is the DCN 3.0 Azalia codec register specification. The header itself does not validate field widths, reserved bits, register access permissions, or endpoint availability.

No local includes or type dependencies are introduced here.

## Risks

- The range starts and ends mid-register-block. A chunk-local consumer view is incomplete for `AZF0ENDPOINT3_AZALIA_F0_PIN_CONTROL_CODEC_CS_OVERRIDE_6` at the start and `AZF0INPUTENDPOINT0_AZALIA_F0_CODEC_INPUT_PIN_PARAMETER_CAPABILITIES` at the end.
- Since this is generated macro data, accidental edits to any literal shift or mask value can silently break register programming while still compiling.
- Repetition across endpoints 4 through 7 makes copy/paste or generator drift hard to detect by inspection; endpoint prefix mismatches would also compile but target the wrong logical endpoint.
- Some fields expose full 32-bit masks (`0xFFFFFFFFL`) while others are narrow. External code must avoid shifting values into full-width fields in a way that depends on signed `long` width or integer promotion assumptions on unusual build targets.
- The input endpoint namespace is similar but not identical to output endpoints (`CODEC_INPUT_*` naming and input pin fields). Treating input endpoint macros as interchangeable with output endpoint macros would be a semantic bug even where field names and bit positions match.

## Unresolved Cross-Chunk References

- Lines before 66714 contain the earlier part of endpoint 3, including the beginning of `PIN_CONTROL_CODEC_CS_OVERRIDE_6` and likely the complete converter/pin blocks for endpoints preceding this tail.
- Lines after 69080 contain the remainder of `AZF0INPUTENDPOINT0_AZALIA_F0_CODEC_INPUT_PIN_PARAMETER_CAPABILITIES`, including the masks for the shifts visible at the end of this chunk and subsequent input endpoint registers.
- Address definitions, register index constants, and any higher-level field access macros are outside this chunk. They must be reviewed in adjacent generated DCN 3.0 register headers and in the AMDGPU/DCN code that includes them to understand actual runtime access paths.
