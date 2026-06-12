# Chunk Research: chunk_70b64247f764_0023

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_sh_mask.h`
Line range: 54291-56556

## Scope

This chunk is a generated-style slice of the DCN 2.1 register shift/mask header. It contains C preprocessor constants for Azalia/HD Audio codec endpoint field shifts (`__SHIFT`) and masks (`_MASK`) used by AMDGPU display/audio register helpers. There are no functions, structs, enums, storage objects, branches, includes, or conditional compilation blocks in this range.

The range contains 2,026 `#define` lines grouped under 224 visible register comments. It starts at the final `_MASK` line for `AZF0ENDPOINT7_AZALIA_F0_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR10`, covers the rest of output codec endpoint 7 pin-control/audio-status field definitions, then covers repeated `AZF0INPUTENDPOINT0` through `AZF0INPUTENDPOINT6` input endpoint blocks and the beginning of `AZF0INPUTENDPOINT7`. It ends inside `AZF0INPUTENDPOINT7_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_MULTICHANNEL_ENABLE2`, after several `__SHIFT` definitions and before the corresponding remaining shifts/masks.

## APIs And Data Defined

The exported API is the macro naming convention consumed by register access layers:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset of a field inside a memory-mapped or indexed Azalia codec register.
- `<REGISTER>__<FIELD>_MASK`: field mask used for packing, clearing, or extracting that field.

Major register families visible in this chunk:

- Output endpoint 7 audio descriptor continuation: `AUDIO_DESCRIPTOR11` through `AUDIO_DESCRIPTOR13`, each defining `MAX_CHANNELS`, `SUPPORTED_FREQUENCIES`, and `DESCRIPTOR_BYTE_2`. The chunk starts with only the final mask for `AUDIO_DESCRIPTOR10`.
- Output endpoint 7 pin-control fields: multichannel enable/mute/channel IDs, lipsync response, HBR capability/enable, sink manufacturer/product/port/description bytes, hot-plug/audio-enabled state, forced unsolicited response payload, configuration default fields, multichannel mode, IEC 60958 channel-status override fields 0-8, association info, digital output status, LPIB snapshot/state/timer, coding type, format-change flags/reason/response, wireless display identification, remote keepalive, audio enable status, and audio enabled/disabled/format-changed interrupt status fields.
- Input endpoint address blocks `azf0inputendpoint0_inputendpointind` through `azf0inputendpoint6_inputendpointind`, plus the initial part of `azf0inputendpoint7_inputendpointind`.
- For each complete input endpoint block, the chunk defines converter audio widget capabilities; converter format, channel/stream ID, digital converter control, supported stream formats, supported size/rates; input pin audio widget and pin capabilities; unsolicited response control and force payload; input pin sense; widget enable; multichannel enable fields for channels 0-7; HBR response; channel allocation; hot-plug/audio-enabled state; configuration default; LPIB snapshot/current/timer fields; input activity/status controls; and audio infoframe fields.

Most input endpoint blocks are structurally identical except for the endpoint number embedded in the macro prefix. The repeated layout is part of the public macro API because consumer tables and register helpers depend on exact generated names.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is generated register-map order:

1. Finish output endpoint 7 audio descriptor and pin-control groups.
2. Define output endpoint 7 channel-status override, LPIB, format-change, keepalive, and audio interrupt-status fields.
3. Enter the input endpoint indexed address blocks.
4. Repeat the same converter/pin/control/status/infoframe field layout for input endpoints 0-6.
5. Start the input endpoint 7 block and stop inside its second multichannel-enable register.

Runtime sequencing is implemented elsewhere by AMDGPU display/audio code that includes this header with the matching offset header and passes these field macros into register read/modify/write helpers.

## State And Data Effects

This chunk has no direct side effects. It does not read or write hardware registers, allocate memory, mutate driver state, or take locks.

The macros indirectly affect hardware state when used by consumers. Incorrect shifts or masks would cause register helper macros to preserve, set, clear, or extract the wrong Azalia codec bits. The affected state surface includes EDID-derived audio descriptors, HDMI/DP sink information, HBR audio enablement, hot-plug audio state, unsolicited response generation, IEC 60958 channel-status metadata, LPIB reporting, audio format-change signaling, input stream/channel routing, pin presence/sense reporting, and audio infoframe fields.

Several visible fields are state-sensitive:

- `AUDIO_ENABLED`, `AUDIO_ENABLE_STATUS`, and audio enabled/disabled/format-changed interrupt fields participate in audio hot-plug and notification state.
- `UNSOLICITED_RESPONSE_*` fields expose hardware event generation; consumers must know enable, tag, payload, and force semantics outside this header.
- `LPIB`, `LPIB_SNAPSHOT_LOCK`, and timer snapshot fields are playback/capture position metadata where stale or incorrectly packed values can break audio position reporting.
- `MULTICHANNEL*_ENABLE`, `MUTE`, and `CHANNEL_ID` fields encode per-channel routing and muting; each four-channel register packs enable/mute/channel ID fields at repeated byte lanes.
- `INFOFRAME` and `CHANNEL_ALLOCATION` fields encode HDMI/DP audio presentation metadata that must match sink capabilities and stream format.

## Dependencies

Visible and inferred dependencies:

- The matching register address/index definitions live in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_offset.h`; this shift/mask header is not sufficient for MMIO or indexed register access by itself.
- DCN 2.1 code includes this file alongside the offset header in places such as `display/dmub/src/dmub_dcn21.c`, `display/dc/gpio/dcn21/*`, `display/dc/irq/dcn21/irq_service_dcn21.c`, and `display/dc/resource/dcn21/dcn21_resource.c`.
- AMDGPU register helper macros such as `REG_GET`, `REG_SET_FIELD`, `REG_UPDATE`, indexed-register helpers, and generated register-field tables depend on exact `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` spelling.
- Audio programming logic outside this chunk maps HDMI/DP audio capabilities and stream state onto Azalia fields such as audio descriptors, lipsync, HBR, channel allocation, channel status, LPIB, and hot-plug audio enablement.
- Hardware register database generation is an external dependency. The local source provides generated constants but does not encode access type, reset value, write-one-to-clear behavior, or validation against silicon documentation.

## Risks And Invariants

- Boundary risk: line 54291 is only `AZF0ENDPOINT7_AZALIA_F0_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR10__DESCRIPTOR_BYTE_2_MASK`; the register comment and earlier descriptor 10 shift/mask fields are before this chunk.
- Boundary risk: line 56556 stops inside `AZF0INPUTENDPOINT7_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_MULTICHANNEL_ENABLE2`; the remaining `MULTICHANNEL7` shifts and all masks for that register continue after this range.
- The chunk has 1,017 `__SHIFT` definitions and 1,009 `_MASK` definitions. The mismatch is explained by the split boundaries: one leading mask without its shifts and multiple trailing shifts without their masks. Complete registers inside the chunk should still have matching shift/mask pairs.
- Field masks must align with their shifts. Wide fields such as sink IDs, port IDs, LPIB values, timer snapshots, unsolicited response payloads, association info, stream formats, and infoframe payload bytes depend on exact width preservation.
- Repeated endpoint blocks are easy to copy or generate with one-off endpoint-number mistakes. A defect may affect only one input endpoint or one channel lane while the other seven instances appear correct.
- The macro namespace is global after inclusion. Including incompatible ASIC-family shift/mask headers in the same translation unit can create duplicate macro names or bind code to the wrong DCN hardware layout.
- This header does not identify which fields are read-only, write-only, sticky, self-clearing, or write-one-to-clear. Consumers must derive access semantics from driver logic or hardware documentation.
- Audio-descriptor and infoframe fields must remain consistent with HDMI/DP audio capability parsing. The macros only define bit layout, not policy for supported codecs, rates, channel counts, or allocation values.

## Unresolved Cross-Chunk References

- The file-level license, include guard, earlier Azalia endpoint definitions, and most of `AZF0ENDPOINT7_AZALIA_F0_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR10` are before line 54291.
- Output endpoint 7 definitions before this range likely define `AUDIO_DESCRIPTOR0` through `AUDIO_DESCRIPTOR10`, channel/speaker fields, and earlier pin-control state needed to interpret the endpoint 7 block as a whole.
- The remainder of `AZF0INPUTENDPOINT7_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_MULTICHANNEL_ENABLE2` and later input endpoint 7 registers continue after line 56556.
- Offset/index definitions for every visible register are in `dcn_2_1_0_offset.h`, outside this chunk.
- Actual register programming sequences, locking, interrupt handling, polling, hot-plug flow, and HDMI/DP audio policy are in consumer driver code and hardware documentation, not in this macro-only slice.
