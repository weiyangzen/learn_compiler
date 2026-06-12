# Chunk Research: chunk_b825eed0bef7_0025

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h`
Line range: 59908-62231

## Scope

This chunk is a generated-style AMD DCE 12.0 register shift/mask header segment. It contains only C preprocessor constants for packed hardware register fields: no functions, structs, storage definitions, executable statements, loops, or branches.

The range starts inside `AZF0ENDPOINT5_AZALIA_F0_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR0`, after its shift definitions and before the following descriptor blocks. It then covers the tail of endpoint 5, all visible field definitions for endpoint 6 and endpoint 7, the complete visible input endpoint 0-2 groups, and the beginning of input endpoint 3 through `AZF0INPUTENDPOINT3_AZALIA_F0_CODEC_INPUT_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES`. The range ends exactly at the last mask for that input endpoint 3 audio-widget-capabilities register.

## API Surface

The exported API is the macro namespace consumed by AMDGPU/DCE register helpers:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

These constants describe bit positions and bit masks for 32-bit Azalia/HD-audio display endpoint registers. The companion register indices are not in this file; for this chunk they are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_offset.h`, including `ixAZF0ENDPOINT5_*`, `ixAZF0ENDPOINT6_*`, `ixAZF0ENDPOINT7_*`, and `ixAZF0INPUTENDPOINT0..3_*`.

Visible output endpoint groups include:

- Endpoint 5 pin audio descriptor masks for descriptor 0 and full shift/mask definitions for descriptors 1-13, with max channels, supported frequencies, and descriptor-byte fields.
- Endpoint 5 pin controls for multichannel enablement, lipsync, HBR capability/enable, sink info and description bytes, hot-plug audio enable, forced unsolicited response, configuration default, multichannel mode, IEC 60958 channel-status override fields, association info, digital output status, LPIB snapshots, coding type, format-change status, wireless display identification, remote keepalive, and audio enable/disable/format interrupt status.
- Complete endpoint 6 and endpoint 7 patterns: converter widget capabilities, converter format, channel/stream ID, digital converter, stream formats, supported size/rates, stripe/ramp/GTC controls, pin widget capabilities, pin capabilities, unsolicited response, pin sense, widget control, speaker/channel/audio descriptors, multichannel controls, sink info, hot plug, channel-status overrides, LPIB, coding/format/wireless/keepalive, and audio interrupt status.

Visible input endpoint groups include:

- Complete input endpoint 0, 1, and 2 patterns for input converter parameters and controls, input pin capabilities, unsolicited response, input pin sense, widget input enable, multichannel enable sets 0-3 and 4-7, HBR, channel allocation, hot plug/audio enable, forced unsolicited response, default configuration, LPIB snapshot/value/timer, input activity/status interrupts, and audio infoframe fields.
- The start of input endpoint 3, covering converter widget capabilities, converter format, channel/stream ID, digital converter, stream formats, supported size/rates, and input-pin audio widget capabilities.

## Control Flow

There is no software control flow in this chunk. Runtime control flow appears only in consumers that include this header and use these macros with register read/write helpers.

The implied hardware programming flow is:

1. Select an Azalia endpoint indirect address/data pair from the offset header.
2. Select an `ix*` indirect register index for the endpoint register.
3. Use these `__SHIFT` and `_MASK` macros to compose or extract field values.
4. Issue MMIO or indirect indexed register reads/writes through AMDGPU display/audio helper code.

For the output endpoint blocks, the fields model HDMI/DP display-audio output programming: converter format and stream ID, digital converter channel-status bits, speaker/channel allocation, EDID-like audio descriptor and sink-info response payloads, hot-plug audio enablement, LPIB reporting, and interrupt status. For the input endpoint blocks, the fields model input converter/pin configuration, activity and infoframe status, HBR, LPIB snapshots, and unsolicited response behavior.

## State And Side Effects

The macros themselves create no runtime state and have no side effects. They populate the preprocessor namespace with hardware field constants.

When used by driver code, the fields represent hardware state such as:

- Audio format, stream ID, channel ID, non-audio/professional/copyright/pre-emphasis/channel-status flags, and keepalive.
- Pin capabilities, HDMI/DP flags, presence/pin sense, widget enablement, and hot-plug audio enable state.
- Audio descriptor capabilities, supported frequencies, max channels, speaker/channel allocation, sink manufacturer/product IDs, port IDs, and sink description bytes.
- Multichannel enable, mute, and channel ID lanes for output endpoint pairs or input endpoint channels.
- LPIB lock/value/timer snapshots and wrap counters.
- Unsolicited response tags, payloads, and force/enable bits.
- Interrupt and status bits for audio enabled, disabled, format changed, input activity, and input channel-layout/infoframe changes.

Many fields are narrow subfields inside a 32-bit register, while some are full-width values (`0xFFFFFFFFL`) such as LPIB, timer snapshots, port IDs, stream formats, and GTC deltas. Callers must preserve unrelated bits during read-modify-write operations.

## Dependencies

This header depends on the matching DCE 12.0 offset header for register indices and endpoint address/data windows. Relevant companion constants include endpoint 5-7 indices around `ixAZF0ENDPOINT5_AZALIA_F0_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR0` through audio interrupt status, and input endpoint 0-3 indices around `ixAZF0INPUTENDPOINT*_AZALIA_F0_CODEC_INPUT_*`.

Runtime consumers depend on AMDGPU register helper macros and indirect endpoint accessors. Nearby AMDGPU DCE generations show the expected pattern: code writes an endpoint index register, reads or writes endpoint data, and uses `REG_SET_FIELD`-style helpers with matching shift/mask definitions to update individual fields.

The semantic source of truth for valid values, reset values, access permissions, and sequencing requirements is not present in this generated mask header. Those details must come from the hardware register database/specification or from the display-audio driver paths that program Azalia endpoints.

## Risks And Invariants

- Boundary incompleteness: line 59908 starts mid-register, so `AUDIO_DESCRIPTOR0` shift definitions are outside this chunk; line 62231 ends before the next input endpoint 3 pin-capability register.
- Generated-header fragility: a wrong mask or shift silently changes hardware programming while still compiling cleanly.
- Shift/mask pairing is mandatory. Each `__SHIFT` must be used with the same register and field's `_MASK`; similarly named endpoint 5/6/7 and input endpoint 0/1/2/3 macros are easy to mix up.
- Repeated endpoint blocks are intentional. Endpoint 6 and 7 mirror output endpoint layouts; input endpoint 0-2 mirror each other. Mechanical edits should preserve those patterns unless checked against the register spec.
- Some fields intentionally share bit positions across related semantics, especially status and clear bits in interrupt/status registers. Duplicate shifts/masks should not be assumed to be accidental.
- `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` rely on 32-bit hardware semantics; consumers should avoid signedness surprises in wider C expressions.
- The macros do not encode read-only, write-only, write-one-to-clear, lock, polling, power-domain, or ordering requirements.

## Unresolved Cross-Chunk References

- Previous chunk needed for `AZF0ENDPOINT5_AZALIA_F0_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR0` shift definitions and preceding endpoint 5 pin/speaker context.
- Previous and subsequent chunks are needed to understand the full file-level include guard and surrounding generated block ordering.
- Subsequent chunk needed for the rest of `AZF0INPUTENDPOINT3`, starting with `AZF0INPUTENDPOINT3_AZALIA_F0_CODEC_INPUT_PIN_PARAMETER_CAPABILITIES`.
- `dce_12_0_offset.h` is required to map these field definitions to indirect register indices and endpoint index/data addresses.
- Driver code outside this source range is required to determine which macros are active on DCE 12.0 hardware, how endpoint instances are selected, and which status bits require explicit clearing or polling.
