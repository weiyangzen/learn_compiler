# Chunk Research: chunk_a9f0c305cffb_0025

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_sh_mask.h`
Line range: 59353-61674

## Scope

This chunk is a data-only slice of the generated DCN 3.1.6 register shift/mask header. It contains C preprocessor constants for Azalia/HDA audio codec endpoint bitfields, mostly under `AZF0ENDPOINT*` and `AZF0INPUTENDPOINT*` register groups.

The requested range starts inside the `AZF0ENDPOINT5_AZALIA_F0_CODEC_PIN_CONTROL_SINK_INFO7` block, covers the tail of endpoint 5, all visible endpoint 6 and endpoint 7 output-codec pin/converter field definitions, and then covers input endpoint 0 through most of input endpoint 3. It ends one line before the final mask for `AZF0INPUTENDPOINT3_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_INPUT_STATUS_CONTROL`, so the chunk is not a standalone syntactic or semantic unit.

There are no functions, structs, enums, inline helpers, executable statements, or include-guard boundaries in this range. The visible content is comments naming register blocks plus 2,033 `#define` constants ending in `__SHIFT` or `_MASK`.

## APIs And Data Defined

- The public surface is a large macro set named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- Each `__SHIFT` macro gives the bit position of a hardware register field; each `_MASK` macro gives the already-positioned bit mask used to extract or update that field.
- The visible endpoint prefixes are `AZF0ENDPOINT5`, `AZF0ENDPOINT6`, `AZF0ENDPOINT7`, `AZF0INPUTENDPOINT0`, `AZF0INPUTENDPOINT1`, `AZF0INPUTENDPOINT2`, and `AZF0INPUTENDPOINT3`.
- Endpoint 5 is partial in this chunk. Visible endpoint 5 blocks cover sink description bytes 12-17, hot-plug control, unsolicited-response forcing, configuration defaults, multichannel-enable high lanes, multichannel mode, IEC 60958 channel-status override registers 0-8, association info, digital output status, LPIB snapshots, coding type, format-changed status, wireless display identification, remote keepalive, and audio enable/disable/format interrupt status.
- Endpoint 6 and endpoint 7 are complete output endpoint repetitions in this range. Each includes converter debug/capability/format/channel-stream/digital-converter fields, stream format and size-rate capability fields, stripe/ramp/GTC controls, pin widget and pin capability fields, unsolicited response, pin sense, widget control, speaker/channel allocation, ACP data, audio descriptors 0-13, multichannel enable groups, lipsync/HBR response fields, sink info 0-8, hot-plug, unsolicited-response force, configuration defaults, channel-status overrides, association info, digital output state, LPIB, coding type, format-changed, wireless-display, remote-keepalive, and audio interrupt status.
- Input endpoint 0 through input endpoint 2 are complete repeated input endpoint groups in this chunk. They define input converter capability/format/stream/digital-converter fields and input pin capability, unsolicited-response, input pin sense, input widget control, multichannel enable groups, HBR, channel allocation, hot-plug, forced unsolicited response, configuration defaults, LPIB, input status, and infoframe fields.
- Input endpoint 3 begins at its address block and reaches `INPUT_STATUS_CONTROL__INPUT_ACTIVITY_UR_ENABLE_MASK` at the chunk end; its `INPUT_CL_CS_INFOFRAME_CHANGE_UR_ENABLE_MASK` and `INFOFRAME` fields continue after this range.

## Control Flow

There is no runtime control flow in this chunk. These macros are compile-time constants consumed by DCN register access code and register-list macros.

The typical consumer flow is:

1. A DCN 3.1.6 source file includes `dcn_3_1_6_offset.h` and `dcn_3_1_6_sh_mask.h`.
2. Register helper macros paste a register and field name into the corresponding `__SHIFT` and `_MASK` macro names.
3. Read-modify-write helpers use the mask to clear or isolate a field, then use the shift to place a new value.
4. The resulting register value is written to the Azalia/HDA codec register selected by the matching `ixAZF0...` offset macro.

This chunk therefore affects control flow indirectly. Incorrect shifts or masks can cause later audio setup, hot-plug handling, stream formatting, channel allocation, HBR enablement, GTC embedding, unsolicited-response generation, LPIB snapshotting, or interrupt masking code to observe or program the wrong hardware bit.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants describe hardware register state for AMD display audio endpoints.
- Consumer-visible hardware state includes converter format fields (`STREAM_TYPE`, `CHANNEL_COUNT`, `BITS_PER_SAMPLE`, `NUMBER_OF_CHANNELS`), channel/stream IDs, digital converter controls (`DIGITAL_ENABLE`, validity/user/content/copyright bits, non-audio and encoded packet controls), pin capabilities and widget controls, speaker/channel allocation, audio descriptor bytes, sink description bytes, hot-plug/audio enabled bits, forced unsolicited response payloads, configuration default fields, IEC 60958 channel status overrides, LPIB snapshots, coding type, format-change status, remote keepalive state, and endpoint interrupt flags/masks/types.
- Repeated endpoint instances carry the same field layout with different macro prefixes. Consumers rely on that prefix to select endpoint-local state while using a common programming model.
- The masks are pre-shifted register masks. A consumer that treats them as unshifted field-width masks would corrupt fields outside the intended bit range.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn316.c` directly includes `dcn/dcn_3_1_6_sh_mask.h` for DCN 3.1.6 DMUB/display register definitions.
- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_offset.h`; it provides the `ixAZF0...` indexed-register offsets corresponding to these field definitions.
- The broader register-access stack depends on generated base-address data and AMD display MMIO helpers that combine register offsets, masks, and shifts into reads, writes, and field updates.
- Field semantics mirror long-lived Azalia/HDA audio register layouts also present in neighboring ASIC headers such as `dcn_3_1_4_sh_mask.h`, `dcn_3_2_0_sh_mask.h`, `dcn_3_5_0_sh_mask.h`, and DCE variants. Similarity is useful for comparison, but DCN 3.1.6 remains the contract for this ASIC.
- Hardware interpretation depends on the Azalia/HDA codec endpoint model, including output endpoints, input endpoints, converter widgets, pin widgets, unsolicited responses, IEC 60958 channel status, HBR audio, and HDMI/DP audio infoframes.

## Risks And Invariants

- The main invariant is exact generated-register-map fidelity. Changing a numeric shift or mask can silently make later MMIO field updates target the wrong bits.
- Macro names are part of the API. Token-pasting register helpers require exact endpoint numbers, register names, field names, and suffixes.
- Shift/mask pairs must agree. For example a field at shift `0x1f` must pair with a high-bit mask such as `0x80000000L`; mismatches compile but corrupt bitfield access.
- Repeated endpoint blocks must remain instance-consistent. Copying an endpoint 6 definition under endpoint 7, or an input endpoint definition under an output endpoint prefix, would compile in many cases but select the wrong hardware endpoint.
- Some fields intentionally use full-register masks such as `0xFFFFFFFFL`, while others are sparse single-bit or multi-bit masks. Validation should compare field shape against the register specification rather than assuming uniform widths.
- Chunk-local analysis sees two split register blocks: endpoint 5 sink info starts before this range, and input endpoint 3 input-status/infoframe definitions continue after this range.
- Since this is generated hardware-interface data, manual edits are high risk unless regenerated from the authoritative register database and checked against the matching offset header.

## Unresolved Cross-Chunk References

- Lines before 59353 contain the start of `AZF0ENDPOINT5_AZALIA_F0_CODEC_PIN_CONTROL_SINK_INFO7` and earlier endpoint 5 register groups.
- Line 61675 contains the missing `AZF0INPUTENDPOINT3_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_INPUT_STATUS_CONTROL__INPUT_CL_CS_INFOFRAME_CHANGE_UR_ENABLE_MASK`; subsequent lines contain the endpoint 3 infoframe fields and later input endpoints.
- The include guard, license header, earlier Azalia controller/stream/root-codec definitions, and closing `#endif` are outside this range.
- The matching `ixAZF0...` register offsets are outside this chunk in `dcn_3_1_6_offset.h`; this range cannot by itself prove that every field block has a corresponding address macro.
- Actual read/write call sites and register-table initializers are outside this generated header, so the chunk identifies available field APIs but not every runtime path that consumes them.
