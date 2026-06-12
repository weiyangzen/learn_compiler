# Chunk Research: chunk_61dc909c46f7_0021

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_sh_mask.h`
Line range: 49654-52102

## Scope

This chunk is a generated AMD DCN 3.2.1 ASIC register shift/mask header slice. It contains only C preprocessor constants for Azalia audio register bit fields: `__SHIFT` macros and corresponding `_MASK` macros. There are no functions, structs, enums, storage definitions, include directives, conditional branches, or executable statements in this range.

The range starts inside `AZALIA_F2_CODEC_INPUT_PIN_CONTROL_MULTICHANNEL1_ENABLE`, after its shift definitions and first mask, then continues through F2 input pin/root/function fields, all F0 stream latency/FIFO blocks for stream0 through stream15, complete F0 output endpoint blocks for endpoint0 through endpoint2, and the beginning of endpoint3. It ends inside `AZF0ENDPOINT3_AZALIA_F0_CODEC_PIN_CONTROL_MULTICHANNEL_ENABLE`, after the first visible mask for `MULTICHANNEL01_ENABLE`.

## APIs And Data Defined

The exported API is a collection of preprocessor names consumed by AMDGPU display/audio register access code. Each register field is represented by one or both of these constants:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset inside a 32-bit hardware register.
- `<REGISTER>__<FIELD>_MASK` gives the field mask as a long integer literal, usually with contiguous bits already positioned.

Major visible macro groups:

- F2 input pin tail: `AZALIA_F2_CODEC_INPUT_PIN_CONTROL_MULTICHANNEL1_ENABLE` tail masks; full `MULTICHANNEL3_ENABLE`, `MULTICHANNEL5_ENABLE`, and `MULTICHANNEL7_ENABLE`; LPIB snapshot, raw LPIB, LPIB timer snapshot, input activity/status, HDMI/DP audio infoframe fields, channel status low/high, and input pin audio widget/pin capability parameter fields.
- F2 root/function block under `addressBlock: azroot_f2codecind`: root vendor/device ID, revision ID, subordinate node count, function power state, subsystem ID byte fields, converter synchronization, codec reset, function subordinate node count, group type, supported size/rates, stream formats, and power states including `CLKSTOP` and `EPSS`.
- F0 stream blocks under `addressBlock: azf0stream0_streamind` through `azf0stream15_streamind`: each stream exposes FIFO sizing, latency counter reset, worst-case latency count, cumulative latency count, and cumulative request count fields.
- F0 output endpoint0, endpoint1, and endpoint2 full blocks: converter capability/control, pin capability/control, audio descriptors, multichannel routing, sink information, hot-plug and unsolicited response controls, configuration default, channel-status overrides, LPIB/status fields, format change, remote keepalive, and audio enabled/disabled/format-changed interrupt fields.
- F0 output endpoint3 partial block: converter capability/control, pin capability/control, audio descriptors 0-13, and the beginning of `CODEC_PIN_CONTROL_MULTICHANNEL_ENABLE`.

## Control Flow

There is no local control flow. The only ordering is generated declaration order:

1. Finish part of an F2 input pin multichannel register from the previous chunk.
2. Emit F2 input pin, root, and function register field constants.
3. Emit the same stream register schema for F0 streams 0-15.
4. Emit repeated endpoint register schemas for endpoint0, endpoint1, and endpoint2.
5. Start endpoint3 and stop mid-register at the chunk boundary.

Runtime behavior is supplied by external driver code that includes this header, selects an indexed Azalia register through companion address/offset macros, reads or writes a 32-bit value, and uses these shifts/masks to pack or unpack fields.

## State And Data Effects

This chunk owns no memory and mutates no software state. Its constants describe hardware register layout state that affects behavior only when used by other code.

Hardware state represented here includes:

- F2 codec input state: multichannel enable/mute/channel ID fields, LPIB snapshot locking and wrap count, input activity, channel layout, unsolicited-response enables, infoframe channel count/allocation/validity, channel status words, and input pin capability bits.
- F2 root/function state: codec identity responses, power-state set/actual fields, clock-stop capability/status fields, subsystem ID byte responses, converter synchronization, reset control, supported audio rate/bit capabilities, supported stream formats, and supported power-state flags.
- F0 stream telemetry/configuration: per-stream FIFO min/max/latency support, latency counter reset, worst-case latency, cumulative latency, and request counters.
- F0 endpoint converter state: widget capabilities, converter format, stream/channel IDs, digital converter flags, supported stream formats and rates, stripe control, ramp rate, GTC embedding control, and GTC counter delta/min/max values.
- F0 endpoint pin/sink state: pin capabilities, unsolicited response configuration, pin sense, output widget enable, speaker/channel allocation, 14 audio descriptors, multichannel pair and odd-channel routing, lipsync, HBR, sink manufacturer/product/port/description fields, hot-plug audio enable, pin default configuration, IEC 60958 channel-status overrides, LPIB snapshots, coding type, format-change reason/response, wireless display identification, remote keepalive, and audio event interrupt flags/masks/types.

## Dependencies

This header slice depends only on the C preprocessor, but it is useful only with the surrounding generated AMD ASIC register headers and driver helpers:

- Sibling DCN 3.2.1 offset/address headers provide the matching register addresses or indexed register IDs for these field names.
- AMDGPU display/audio register helpers combine `_MASK` and `__SHIFT` constants when programming or decoding MMIO and indexed Azalia registers.
- Higher-level DCN audio code decides which stream or endpoint prefix corresponds to a display link, connector, or audio stream.
- The hardware register database or generator that produced this header is the external source of truth for legal field encodings and reset/access semantics.

No local type definitions, include guards, helper macros, or call sites are visible in this chunk.

## Risks And Invariants

- Boundary integrity is important. The chunk begins in the middle of `AZALIA_F2_CODEC_INPUT_PIN_CONTROL_MULTICHANNEL1_ENABLE` and ends in the middle of endpoint3 `CODEC_PIN_CONTROL_MULTICHANNEL_ENABLE`.
- These macros are positional hardware contracts. A wrong shift or mask can silently alter the wrong bit, decode status incorrectly, or preserve/clear reserved bits incorrectly in a read/modify/write sequence.
- Endpoint0, endpoint1, endpoint2, and the visible part of endpoint3 are near-duplicates with only the endpoint number changed. Generation drift or accidental cross-endpoint macro use would compile cleanly but target the wrong field.
- Stream0 through stream15 are also duplicated schemas. Manual edits or ad hoc consumers should avoid assuming stream count or endpoint count from this chunk alone because adjacent chunks may contain other related blocks.
- Several masks use high bits or full-register values, including `0x80000000L`, `0xC0000000L`, `0xF0000000L`, and `0xFFFFFFFFL`. Consumers should use the established unsigned register helper types to avoid width/sign surprises.
- The macros do not define legal enum values, access permissions, reset values, or write-one-clear behavior. Correct use still depends on external hardware documentation and driver conventions.

## Unresolved Cross-Chunk References

- Lines before 49654 contain the beginning of `AZALIA_F2_CODEC_INPUT_PIN_CONTROL_MULTICHANNEL1_ENABLE`, including its comment, shifts, and first mask.
- Lines after 52102 contain the rest of endpoint3 `CODEC_PIN_CONTROL_MULTICHANNEL_ENABLE` masks and subsequent endpoint3 pin/status/control definitions.
- The corresponding DCN 3.2.1 register address and indexed-register offset macros are outside this chunk.
- Driver call sites that consume these macros, plus helper macros that combine shifts and masks, are outside this requested range.
- The generator input or canonical hardware register specification for `dcn_3_2_1_sh_mask.h` is not visible here, so individual bit positions cannot be independently validated from this chunk alone.
