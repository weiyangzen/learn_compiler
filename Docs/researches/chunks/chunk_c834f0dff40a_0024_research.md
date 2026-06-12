# Chunk Research: chunk_c834f0dff40a_0024

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`
Line range: 56860-59229

## Scope

This chunk is a generated DCN 3.6.0 shift/mask header slice for Azalia function-0 endpoint indirect register fields. It starts in the middle of the `AZF0ENDPOINT2_AZALIA_F0_CODEC_PIN_CONTROL_SINK_INFO4` block, covers the rest of endpoint 2, complete endpoint 3 and endpoint 4 blocks, a complete endpoint 5 block, and the beginning of endpoint 6 through `AZF0ENDPOINT6_AZALIA_F0_PIN_CONTROL_CODEC_CS_OVERRIDE_4`.

The range is preprocessor data only. It contains no functions, structs, enums, inline helpers, executable statements, or direct MMIO access. The visible API consists of 2,051 `#define` directives that expose bit positions and masks for generated register-field names.

## APIs And Data Defined

- The public API is the generated macro naming contract `AZF0ENDPOINT<n>_<REGISTER>__<FIELD>__SHIFT` and `AZF0ENDPOINT<n>_<REGISTER>__<FIELD>_MASK`.
- All visible macros define compile-time constants: shift counts such as `0x0`, `0x8`, `0x10`, `0x18`, and bit masks such as `0x00000001L`, `0x000000FFL`, `0x0000FF00L`, `0xFFFFFFFFL`, and `0x80000000L`.
- Endpoint 2 coverage is a tail fragment: sink description bytes, hot-plug/audio-enable control, unsolicited-response forcing, configuration-default response fields, multichannel controls, IEC 60958 channel-status override fields, association info, digital output status, LPIB snapshot/state fields, coding type, format-change status, wireless-display identification, remote keepalive, audio enable/disable/format-change interrupt status, and endpoint fine-grain clock-gating repeat disable.
- Endpoint 3 and endpoint 4 each expose the same broad register-field groups: converter audio widget capabilities, converter format and channel/stream controls, digital converter controls, supported stream formats and sample sizes/rates, stripe/ramp/GTC controls, pin widget capabilities, unsolicited-response and pin-sense fields, widget and speaker mapping controls, ACP packet fields, audio descriptor slots 0-13, multichannel enable/mute/channel-id fields, lipsync and HBR fields, sink identity/description/port-id fields, hot-plug/audio-enable state, configuration-default fields, channel-status overrides 0-8, association info, output-active state, LPIB fields, coding type, format-change fields, wireless display identification, remote keepalive, audio interrupt status, and endpoint clock-gating repeat disable.
- Endpoint 5 mirrors the endpoint 3/4 layout but includes an extra visible `AZF0ENDPOINT5_AZALIA_F0_CODEC_CONVERTER_CONTROL_GTC_OFFSET_DEBUG` block. That block defines `GTC_OFFSET_DEBUG` at shift `0x0` with mask `0xFFFFFFFFL`.
- Endpoint 6 coverage starts at its address-block marker and continues through converter fields, pin fields, audio descriptors, multichannel and sink fields, hot-plug/configuration fields, and the first five IEC 60958 channel-status override blocks. The chunk ends at `AZF0ENDPOINT6_AZALIA_F0_PIN_CONTROL_CODEC_CS_OVERRIDE_4__IEC_60958_CS_CGMS_A_VALID_MASK`; `CODEC_CS_OVERRIDE_5` and later endpoint 6 fields are outside this range.
- Address-block comments mark endpoint transitions at lines 57075, 57635, 58195, and 58756 for `azf0endpoint3_endpointind` through `azf0endpoint6_endpointind`.

## Control Flow

There is no runtime control flow in this chunk. It is a generated field-definition table consumed through macro expansion.

The typical consuming flow is:

1. DCN36 code includes `dcn_3_6_0_offset.h` and this matching `dcn_3_6_0_sh_mask.h`.
2. Register-list macros or field helper macros paste a register token and field token into `REG__FIELD_MASK` or `REG__FIELD__SHIFT` names.
3. Helpers use the shift and mask constants to construct, extract, or update bitfields in values read from or written to MMIO registers.
4. The actual control decisions occur in consumer code, while this header supplies the bit layout contract.

Incorrect constants in this chunk can indirectly change control flow in consumers by causing field extraction tests to read the wrong bit, or by causing update helpers to set/clear the wrong hardware field.

## State And Data Effects

- The chunk has no mutable C state and performs no reads or writes by itself.
- Its constants describe hardware state fields in Azalia endpoint converter and codec pin registers.
- Hardware state represented here includes stream format/channel binding, digital converter state, GTC timing metadata, pin sense and unsolicited response state, channel/speaker allocation, ACP data bytes, audio descriptor bytes, multichannel enable/mute/channel IDs, display-audio lipsync, high bit-rate audio capability/enablement, sink identity and text description bytes, hot-plug and audio-enabled state, default pin configuration, IEC 60958 channel-status override values, association metadata, LPIB snapshot and timer values, coding type, format-change status, wireless-display identification, remote keepalive, interrupt status, and endpoint clock-gating repeat-disable state.
- Endpoint instance number is part of the data contract. The same field spelling under `AZF0ENDPOINT3`, `AZF0ENDPOINT4`, `AZF0ENDPOINT5`, or `AZF0ENDPOINT6` refers to a different hardware endpoint.
- Many 8-bit byte lanes use the repeated mask pattern `0x000000FFL`, `0x0000FF00L`, `0x00FF0000L`, and `0xFF000000L`; consumers depend on the matching shift/mask pair rather than deriving it dynamically.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn36/dcn36_resource.c` includes this header with `dcn_3_6_0_offset.h` and then includes `reg_helper.h`, making these field macros available to DCN36 resource/register-table setup.
- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn36.c` includes this header and uses `FD_MASK(reg, field)` / `FD_SHIFT(reg, field)` style expansion when building DMUB register metadata.
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn36/irq_service_dcn36.c` includes this header alongside the offset header for interrupt-service register access.
- The companion offset definitions are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_offset.h`; this chunk only supplies field positions and masks, not register addresses or base indices.
- Runtime read/modify/write behavior depends on AMD display register helpers such as `BASE(...)`, `REG_OFFSET_EXP(...)`, `FD_MASK(...)`, `FD_SHIFT(...)`, and the wider DC/DCE audio, AFMT, DIO, IRQ, and DMUB infrastructure.

## Risks And Invariants

- Numeric fidelity is the key invariant. A wrong mask or shift still compiles but can silently update or test the wrong hardware bit.
- Shift/mask pairs must remain consistent. For example, byte-lane fields with shift `0x8` must pair with `0x0000FF00L`, and high-bit controls such as `AUDIO_ENABLED` at shift `0x1f` must pair with `0x80000000L`.
- The generated endpoint repetition is intentional. Bulk refactors that deduplicate endpoint 3/4/5/6 names would break token-pasting consumers that require exact macro identifiers.
- The endpoint 5-only `CODEC_CONVERTER_CONTROL_GTC_OFFSET_DEBUG` block is a visible asymmetry in this chunk. Validators should not assume identical register-block counts for every endpoint without checking the generated register database.
- The chunk begins and ends inside register blocks. Line 56860 starts after the first `SINK_INFO4` shift line for endpoint 2, and line 59229 ends before the endpoint 6 `CODEC_CS_OVERRIDE_5` block. Chunk-local analysis must account for these boundary splits.
- All macros use unsuffixed integer-looking hex constants with an `L` suffix for masks. Changing suffixes or widths can alter type behavior in preprocessor expressions on some build targets.
- Because this is generated hardware-description material, manual edits are high risk unless they come from a documented hardware database correction.

## Unresolved Cross-Chunk References

- Lines before 56860 contain the start of endpoint 2 and the earlier fields of `AZF0ENDPOINT2_AZALIA_F0_CODEC_PIN_CONTROL_SINK_INFO4`, including `DESCRIPTION0__SHIFT`.
- Lines after 59229 contain the remainder of endpoint 6, starting with `AZF0ENDPOINT6_AZALIA_F0_PIN_CONTROL_CODEC_CS_OVERRIDE_5`, and likely continue through the rest of the endpoint 6 pin/status fields and later header content.
- Register addresses and endpoint indirect indices are outside this chunk and require `dcn_3_6_0_offset.h`.
- Exact runtime users of each Azalia audio field are outside this chunk; the visible dependencies only show that DCN36 resource, DMUB, and IRQ code include the header.
- Hardware meaning for field values, reset values, access permissions, and whether each field is read-only, write-only, or write-1-clear is not encoded in this shift/mask header.
