# Chunk Research: chunk_2ce0f9429ef9_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_offset.h`
Line range: 15575-16273

## Scope

This chunk is the final slice of the generated DCN 3.0.2 register offset/index header. It contains Azalia F0 codec endpoint indirect-register index macros and the closing `#endif` for the header guard. There are no C functions, structs, enums, storage definitions, or executable statements in this range.

The range starts in the tail of output endpoint 1, at `ixAZF0ENDPOINT1_AZALIA_F0_CODEC_PIN_CONTROL_SINK_INFO5`, then covers complete output endpoint blocks 2 through 7, complete input endpoint blocks 0 through 7, and ends with the file-level include-guard close at line 16273.

## APIs And Data Defined

The exposed API is a set of preprocessor constants whose names encode an Azalia/HDA function 0 endpoint register and whose values are indirect register indices relative to the address block comments' base address `0x0`.

- `ixAZF0ENDPOINT1_*`: tail of output endpoint 1 pin-control/audio-status index definitions, from sink information bytes 5-8 through hot-plug, unsolicited response force, default configuration, multichannel mode, IEC 60958 channel-status override words 0-8, association/digital-output status, LPIB snapshots, coding/format status, wireless display identification, remote keepalive, audio enable status, and audio interrupt status.
- `ixAZF0ENDPOINT2_*` through `ixAZF0ENDPOINT7_*`: complete repeated output endpoint schemas. Each block defines converter capability/control indices `0x0001`-`0x0009` and `0x000c`-`0x000e`, pin capability/control indices beginning at `0x0020`, audio descriptor indices `0x0028`-`0x0035`, sink info indices `0x003a`-`0x0042`, hot-plug/configuration/multichannel/channel-status override indices `0x0054`-`0x0062`, LPIB/coding/format/keepalive indices `0x0064`-`0x006a`, and audio enable/interrupt status indices `0x006b`-`0x006e`.
- `ixAZF0INPUTENDPOINT0_*` through `ixAZF0INPUTENDPOINT7_*`: complete repeated input endpoint schemas. Each block defines input converter capability/control indices `0x0001`-`0x0006`, input pin capability/control indices `0x0020`-`0x0024`, multichannel/HBR indices `0x0036`-`0x0038`, channel allocation and hot-plug/configuration indices `0x0053`-`0x0056`, LPIB snapshot indices `0x0064`-`0x0066`, and input status/infoframe indices `0x0067`-`0x0068`.

These are offset/index constants only. Field-level shifts and masks for the same register names are expected in companion `_sh_mask.h` headers.

## Control Flow

There is no runtime control flow in this chunk. All behavior is compile-time macro substitution.

At runtime, external AMD display/audio code selects an Azalia endpoint, writes one of these `ix...` values to the corresponding indirect index/address register, and reads or writes the matching data register. The driver control flow that sequences stream format programming, pin control, hot-plug handling, LPIB snapshots, and interrupt/status processing is outside this header.

## State And Data Effects

The chunk itself has no storage and mutates no software or hardware state. Its constants describe hardware-accessible Azalia F0 endpoint state:

- Output converter state: widget capabilities, converter format, channel/stream ID, digital converter control, supported stream formats and size/rate capabilities, stripe/ramp controls, and GTC embedding/counter delta registers.
- Output pin state: pin capabilities, unsolicited response control, pin sense, widget/output control, speaker/channel allocation, audio descriptors, multichannel mapping, lipsync/HBR response, sink info bytes, hot-plug control, default configuration, channel-status overrides, association and digital-output status, LPIB snapshots, codec coding type, format-change status, wireless display identification, keepalive, and audio enable/interrupt status.
- Input converter and pin state: input converter format/stream controls, input pin capabilities/sense/widget control, multichannel and HBR response, channel allocation, hot-plug and forced unsolicited response, default configuration, LPIB snapshots, input status control, and infoframe state.

Wrong values here would redirect indirect register accesses to the wrong hardware register even if masks, shifts, and caller logic are otherwise correct.

## Dependencies

- The chunk depends on the file-level include guard whose opening is before this range and whose closing `#endif` is at line 16273.
- The address-block comments (`azf0endpoint*_endpointind` and `azf0inputendpoint*_inputendpointind`) imply endpoint-specific indirect addressing windows; the MMIO registers or helper macros that select those windows are defined elsewhere.
- Consumers depend on matching DCN 3.0.2 shift/mask definitions for bitfield extraction and update. This header supplies register indices, not bit layouts.
- Register-access helper macros in AMD DC code conventionally combine generated address/index constants with generated field masks and shifts; those helpers and register tables are outside this chunk.
- The naming and numeric layout depend on the DCN 3.0.2 ASIC register database and HD Audio/HDMI/DP audio semantics for converter widgets, pin widgets, sink info, HBR, LPIB, channel status, and unsolicited responses.

## Risks And Invariants

- The chunk begins mid-block. Lines before 15575 are required to reconstruct the full output endpoint 1 register-index set.
- Endpoint repetitions are highly regular. A typo in an endpoint number or register-family name would still compile but could make a caller target a different endpoint or an unrelated indirect index.
- Numeric index stability is the main invariant. Reordering, deleting, or changing any `0x....` literal can break hardware access because consumers use these macros as ABI-like register identifiers for the ASIC.
- Output and input endpoint schemas intentionally differ. Output endpoints include audio descriptors, sink info, channel-status override words, coding type, format-change status, wireless display identification, remote keepalive, and audio enable/interrupt status; input endpoints use a smaller input-specific schema with channel allocation, input status control, and infoframe indices.
- Several index ranges have intentional gaps, such as output converter indices skipping `0x000a`-`0x000b`, output pin controls jumping from `0x0042` to `0x0054`, and input pin controls jumping from `0x0038` to `0x0053`. Tools should not renumber or infer contiguous allocation.
- The closing `#endif` belongs to the whole header. Removing or duplicating it would affect every translation unit that includes this generated file.
- Manual edits are risky because this file is generated-style hardware data; validation should compare against the DCN 3.0.2 register source or known-good generated headers.

## Unresolved Cross-Chunk References

- The beginning of output endpoint 1, including its converter definitions and early pin-control indices, is before this chunk.
- Earlier output endpoint blocks 0 and most of 1 are outside the range and are needed to confirm complete symmetry across all output endpoints.
- The include guard opening, license, and earlier address blocks are outside this chunk.
- The matching `_sh_mask.h` field definitions for these `ix...` register indices are outside this file and are required to understand bit-level semantics.
- Runtime users that perform indirect register reads/writes, endpoint selection, locking, and sequencing are outside this header.
- The generated register schema or hardware specification that proves the endpoint counts and index values for DCN 3.0.2 is not visible in this chunk.
