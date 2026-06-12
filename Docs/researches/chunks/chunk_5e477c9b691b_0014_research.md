# Chunk Research: chunk_5e477c9b691b_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_3_sh_mask.h`
Line range: 32101-34415

## Scope

This chunk is a generated AMD DCN 3.0.3 shift/mask header slice. It contains preprocessor constants for Azalia/HD Audio display endpoint register fields, not executable C. The exported surface is `#define` macros whose names encode the endpoint instance, register, bit field, and whether the value is a `__SHIFT` or `_MASK`.

The requested range starts inside the existing `AZF0ENDPOINT5_AZALIA_F0_PIN_CONTROL_CODEC_CS_OVERRIDE_0` field group and ends inside `AZF0INPUTENDPOINT4_AZALIA_F0_CODEC_INPUT_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES`. It therefore contains several complete generated blocks plus partial boundary blocks.

Visible counts in this range:

- 2,032 `#define` lines total.
- 1,017 `__SHIFT` macros and 1,015 `_MASK` macros; the mismatch is from chunk boundaries, not from a visible complete register group.
- 262 visible register comment sections.
- Seven visible `addressBlock` starts: `azf0endpoint6_endpointind`, `azf0endpoint7_endpointind`, and `azf0inputendpoint0_inputendpointind` through `azf0inputendpoint4_inputendpointind`.

## APIs And Data Defined

The chunk defines field-level constants for several repeated Azalia endpoint families:

- Tail of `AZF0ENDPOINT5`: IEC 60958 channel-status override fields, codec pin association/output/LPIB/coding/format/keepalive fields, audio enable status, and audio enabled/disabled/format-changed interrupt status fields.
- Complete `AZF0ENDPOINT6` and `AZF0ENDPOINT7` output endpoint blocks: converter audio widget capabilities, converter format, channel/stream ID, digital converter flags, stream formats, supported size/rates, stripe/ramp/GTC controls, pin widget capabilities, pin capabilities, unsolicited response, pin sense, widget control, channel speaker, audio descriptors 0-13, multichannel enable groups, lip-sync/HBR response, sink info, hot-plug control, forced unsolicited response, default configuration, IEC 60958 channel-status overrides, LPIB snapshots, format change, remote keepalive, audio enable status, and audio interrupt status.
- Complete `AZF0INPUTENDPOINT0` through `AZF0INPUTENDPOINT3` input endpoint blocks: input converter capability/format/channel-stream/digital-converter/stream-format/rate-size fields, input pin widget and pin capabilities, unsolicited response, input pin sense, widget control, multichannel enable groups, HBR response, channel allocation, hot-plug control, forced unsolicited response, default configuration, LPIB snapshot/readback fields, input status control, and audio infoframe fields.
- Start of `AZF0INPUTENDPOINT4`: input converter capability/format/channel-stream/digital-converter/stream-format/rate-size fields and the first three shifts of input pin audio widget capabilities.

The macros follow the generated convention:

- `<REGISTER>__<FIELD>__SHIFT` gives the starting bit for packing or extracting a field.
- `<REGISTER>__<FIELD>_MASK` gives the field mask in the register value.

Prominent field groups include converter format fields (`NUMBER_OF_CHANNELS`, `BITS_PER_SAMPLE`, sample base divisor/multiple/rate, stream type), digital converter flags (`DIGEN`, validity/config/copy/non-audio/professional bits, channel status `CC`, `KEEPALIVE`), pin/sink capability fields, EDID/ELD-like sink info payload fields, IEC 60958 channel-status override fields, multichannel enable/mute/channel ID fields, hot-plug/audio enabled status fields, LPIB position snapshot fields, and interrupt flag/mask/type fields.

## Control Flow

There is no runtime control flow in this chunk. There are no functions, branches, loops, conditionals, inline helpers, or preprocessor `#if` blocks within the requested range.

The only local ordering is generated register-map ordering:

1. Finish part of endpoint5 pin/channel-status and audio status metadata.
2. Define complete output endpoint6 and endpoint7 metadata.
3. Define complete input endpoint0 through input endpoint3 metadata.
4. Start input endpoint4 metadata.

Runtime sequencing is entirely in consumers that include this header, select an endpoint instance, read or write the companion register offset, and use these masks/shifts to pack or decode register values.

## State And Data Effects

This chunk declares no storage and directly mutates no software or hardware state. It does not access MMIO, allocate memory, take locks, or call helper APIs.

The constants indirectly affect hardware state when AMDGPU display/audio code uses them with register access helpers. Incorrect values in this chunk could cause consumer code to:

- Program the wrong audio stream format, bit depth, rate, channel count, stream ID, or channel ID.
- Mis-set HDMI/DP audio channel status bits such as IEC 60958 sampling frequency, word length, channel numbers, CGMS-A, clock accuracy, or original sampling frequency.
- Misinterpret sink capabilities, pin sense, hot-plug/audio enabled state, HBR support, channel allocation, or infoframe-valid state.
- Mishandle audio enable/disable/format-change interrupt flags, masks, or interrupt type fields.
- Read inconsistent LPIB/cyclic-buffer position snapshots if lock and snapshot masks are wrong.
- Break repeated endpoint isolation by applying endpoint6/7 or inputendpoint0-4 field constants to the wrong companion offset macro.

## Dependencies

Visible and inferred dependencies:

- Companion offset definitions for `dcn_3_0_3` provide the MMIO register addresses corresponding to these field names; this file only gives bit positions and masks.
- AMDGPU DC register access helpers use paired shift/mask macros to compose `REG_SET`, `REG_UPDATE`, `REG_GET`, or generated register-table operations.
- The generated naming convention is part of the API: consumers expect `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` symbols to exist with exactly matching register and field names.
- Hardware register database generation is an external dependency. The source slice does not define legal enum values, access type, reset values, or reserved-bit policy.
- The hardware domains represented here are Azalia function 0 display-audio output endpoints and input endpoints for DCN 3.0.3. Correct use depends on endpoint routing/resource code outside this header.
- Audio/HDMI/DP semantics for IEC 60958 channel status, HBR, ELD/sink info, infoframes, and LPIB position tracking are defined by hardware specs and higher-level display/audio code, not by this macro-only chunk.

## Risks And Invariants

- Boundary risk: line 32101 starts after the `IEC_60958_CS_MODE__SHIFT` definition for `AZF0ENDPOINT5_AZALIA_F0_PIN_CONTROL_CODEC_CS_OVERRIDE_0`, while its mask remains visible in this chunk. Treating this chunk as self-contained creates an apparent shift/mask imbalance.
- Boundary risk: line 34415 ends after only three `AZF0INPUTENDPOINT4_AZALIA_F0_CODEC_INPUT_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES` shift macros. The rest of that register's shifts and all visible masks for the group continue after the range.
- Complete visible register groups should preserve a one-to-one field pairing between `__SHIFT` and `_MASK`; consumers often rely on both symbols.
- Repeated endpoint blocks are highly regular. Output endpoint6 and endpoint7 appear structurally parallel, and inputendpoint0-3 appear structurally parallel. Instance-number typos can compile while targeting the wrong endpoint metadata.
- Masks covering high bits, such as `AUDIO_ENABLED`, `INFOFRAME_VALID`, multichannel channel IDs, and configuration-default fields, require unsigned 32-bit-safe operations in consumers.
- Fields named `FLAG`, `MASK`, `TYPE`, `ACK`, `UR_ENABLE`, `FORCE`, `LOCK`, `HOT_PLUG`, and `AUDIO_ENABLED` are behaviorally sensitive because they likely control interrupts, unsolicited responses, snapshot locking, or live hardware status.
- This is generated hardware ABI data. Manual edits are risky because wrong shifts/masks can silently corrupt MMIO programming without compiler errors.
- The field constants must remain synchronized with the companion offset header and with any generated register tables in DCN 3.0.3 display/audio code.

## Unresolved Cross-Chunk References

- The preceding chunk contains the start of `AZF0ENDPOINT5_AZALIA_F0_PIN_CONTROL_CODEC_CS_OVERRIDE_0`, including the register comment and `IEC_60958_CS_MODE__SHIFT` at line 32100.
- Earlier endpoint5 converter, pin capability, audio descriptor, multichannel, sink info, hot-plug, and default configuration fields are before this range.
- The remainder of `AZF0INPUTENDPOINT4_AZALIA_F0_CODEC_INPUT_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES` follows this range, beginning with additional shifts at line 34416 and then its masks.
- Later inputendpoint4 pin capability/control fields and any following input endpoint blocks are outside this chunk.
- The file-level license, include guard, earlier/later register families, and final `#endif` are outside the requested line range.
- Companion offset macros and all consumer call sites are outside this chunk, so exact register addresses, endpoint selection logic, programming order, locking, polling, interrupt handling, and legal field values remain cross-file references.
