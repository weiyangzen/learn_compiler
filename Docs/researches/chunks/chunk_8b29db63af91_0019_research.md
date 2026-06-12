# Chunk Research: chunk_8b29db63af91_0019

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`
Line range: 39892-42110

## Scope

This chunk is a generated DCN 3.5.0 register shift/mask header slice. It contains only C preprocessor `#define` constants for hardware register bitfields; there are no functions, structs, enums, inline helpers, or executable statements.

The range starts at the tail of the `DP_DPHY_SYM320` CRC definitions, then covers complete blocks for HPO stream encoder/audio/video packet/DP PHY instances, and ends mid-way through the `DP_SYM32_ENC3` SDP GSP control definitions. The chunk has 2,219 visible `#define` lines: 1,114 `__SHIFT` definitions and 1,105 `_MASK` definitions. The shift/mask count is uneven because both boundaries split surrounding register groups.

Major visible line groups are:

- `DP_DPHY_SYM320`: only `DP_DPHY_SYM32_CRC_COUNT` symbol-count shift/mask at lines 39892-39893.
- Instance 1 stream path: `DP_STREAM_ENC1` at lines 39894-39937, `APG1` at 39938-39995, `DME6` at 39996-40021, `VPG6` at 40022-40189, `DP_SYM32_ENC1` at 40190-40651, and `DP_LINK_ENC1` at 40652-40657.
- `DP_DPHY_SYM321` at lines 40658-40841, including control/status, virtual-channel rate/SAT, test-pattern, error-status, symbol-override, and CRC fields.
- Instance 2 stream path: `DP_STREAM_ENC2` at lines 40842-40885, `APG2` at 40886-40943, `DME7` at 40944-40969, `VPG7` at 40970-41137, and `DP_SYM32_ENC2` at 41138-41599.
- Instance 3 stream path start: `DP_STREAM_ENC3` at lines 41600-41643, `APG3` at 41644-41701, `DME8` at 41702-41727, `VPG8` at 41728-41895, and the beginning of `DP_SYM32_ENC3` at 41896-42110.

## APIs And Data Defined

The public API surface is a set of macros with the generated naming contract:

- `REGISTER__FIELD__SHIFT` gives the bit position used to shift a field value.
- `REGISTER__FIELD_MASK` gives the already-shifted bit mask for that field.
- Consumers form these names with token-pasting helpers such as `FD_SHIFT(reg, field)` and `FD_MASK(reg, field)`, so the macro spelling is part of the ABI between generated headers and display driver code.

The visible register families define fields for:

- DP stream encoder clocks, input muxing, audio muxing, clock-ramp FIFO enable/reset/status/error, calibrated FIFO levels, and spare registers for instances 1-3.
- APG audio packet generator reset/enable, stream ID, channel-count override, debug audio generation, ACP/audio-info packet source selection, audio CRC generation/result/status, FIFO overflow status/clear, output-active status, memory power, and spare registers for APG1-APG3.
- DME metadata engine control for instances numbered `DME6`, `DME7`, and `DME8`: HUBP requestor ID, engine enable, stream type, double-buffer pending/taken/clear, disable, missed-transmission status/clear, and memory power state.
- VPG generic packet support for instances `VPG6`, `VPG7`, and `VPG8`: generic packet byte access, 15 generic SDP frame-update bits, 15 immediate-update bits, update-pending bits, generic status, memory power state, ISRC 1/2 data access, and MPEG info bytes.
- `DP_SYM32_ENC1` and `DP_SYM32_ENC2` complete high-performance DP stream symbol encoder field maps: encoder enable/status, video FIFO and timing MSA fields, pixel format and double-buffer update controls, hblank control, 15 SDP GSP control registers, SDP/audio packet control, metadata packet control, VBID/MSA/stream control, panel replay, video CRC control/results/status, memory power, and spare.
- `DP_LINK_ENC1` clock control/spare and `DP_DPHY_SYM321` physical-symbol encoder control/status/test/CRC fields.
- The beginning of `DP_SYM32_ENC3`, through `DP_SYM32_ENC_SDP_GSP_CONTROL7` line-number and the first two masks for control 7.

## Control Flow

This chunk has no runtime control flow. Its effect appears when other DCN35 display code initializes register tables and later uses register helpers:

1. DCN35 code includes `dcn_3_5_0_offset.h` for register offsets and this file for masks/shifts.
2. Resource and object headers paste instance names through macros such as `SRI_ARR`, `SRI`, and `SE_SF` to build register-address tables and field tables.
3. Register helpers such as `REG_UPDATE`, `REG_UPDATE_2`, `REG_GET`, `REG_WAIT`, and DMUB-specific helpers receive the shift/mask constants through `FD(...)`-style tuples.
4. Runtime display paths then use those tables to program HPO DP stream encoders, VPG/APG packet generators, metadata engines, DP PHY test/CRC controls, and link/stream encoder clocks.

The visible definitions influence control indirectly: an incorrect mask or shift can make an otherwise valid register write alter the wrong bits, leave status polling unable to observe completion, or decode a status bit incorrectly.

## State And Data Effects

The chunk itself has no mutable state and performs no I/O. It supplies compile-time constants that consumers use for MMIO bitfield manipulation.

The hardware state affected by consumers includes DP stream clock enables, pixel/audio input selection, FIFO reset and calibration status, APG audio packet and CRC state, DME metadata packet scheduling and double buffering, VPG generic/ISRC/MPEG packet payload state, DP symbol encoder MSA/pixel-format/SDP/audio/video CRC state, memory-power controls, and DP PHY test-pattern/CRC/error-status state.

Several fields are status or clear-on-write style controls visible by name, including `*_RESET_DONE`, `*_PENDING`, `*_TAKEN_CLR`, `*_TRANSMISSION_MISSED_CLR`, `*_DONE_CLEAR`, `*_FIFO_OVERFLOW_STATUS_CLEAR`, CRC status/results, and update-pending bits. These names imply consumers must preserve normal read-modify-write discipline and avoid treating every field as a simple persistent configuration bit.

## Dependencies

- Direct include users of this generated header include `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn35.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn35/irq_service_dcn35.c`, and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn35/dcn35_resource.c`.
- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_offset.h`; this chunk only defines bitfield positions and masks, not register addresses.
- Token-pasting consumers depend on `FD_SHIFT` and `FD_MASK` definitions in `dmub_reg.h` and on display register helper conventions in `reg_helper.h`.
- DCN35 resource/object headers reference these families through instance-generic names, for example `SRI_ARR(VPG_GSP_FRAME_UPDATE_CTRL, VPG, id)`, `SRI_ARR(DME_CONTROL, DME, id)`, and HPO DP stream encoder register/field lists.
- Runtime users are spread across HPO stream encoder code, DIO stream encoder metadata handling, VPG packet programming, APG/audio support, and resource initialization. This chunk alone does not show those call sites.

## Risks And Invariants

- Exact generated-map fidelity is the main invariant. A one-bit shift or mask error can silently corrupt display hardware programming.
- Macro spelling is an API. Renaming `REGISTER__FIELD__SHIFT` or `REGISTER__FIELD_MASK` breaks token-pasting consumers even if the numeric value remains unchanged.
- Instance numbering is non-obvious and must be preserved: the visible stream paths pair `DP_STREAM_ENC1/APG1/DP_SYM32_ENC1` with `DME6/VPG6`, then `DP_STREAM_ENC2/APG2/DP_SYM32_ENC2` with `DME7/VPG7`, and then `DP_STREAM_ENC3/APG3/DP_SYM32_ENC3` with `DME8/VPG8`.
- Many register groups are repeated across instances with near-identical fields. Copy/paste or generator drift can compile cleanly while mapping a field to the wrong instance or bit.
- Some masks cover multi-bit fields, such as FIFO error, payload size, line number, MSA data, CRC counts, packet bytes, and memory power state. Callers must shift values before masking through the established helper path rather than writing raw field values directly.
- Status and clear fields share registers with control fields. Incorrect read-modify-write handling around clear bits can acknowledge events unintentionally or fail to clear sticky state.
- The range is not a standalone syntactic or semantic unit: it starts after the beginning of `DP_DPHY_SYM320` CRC fields and ends before completing `DP_SYM32_ENC3_DP_SYM32_ENC_SDP_GSP_CONTROL7`.

## Unresolved Cross-Chunk References

- Earlier lines contain the start of `DP_DPHY_SYM320` CRC definitions, including CRC config/status fields that precede the visible `CRC_COUNT` pair.
- Later lines contain the remaining masks for `DP_SYM32_ENC3_DP_SYM32_ENC_SDP_GSP_CONTROL7`, subsequent GSP controls 8-14, and the rest of the `DP_SYM32_ENC3` stream encoder field map.
- The corresponding register offsets and base-index values are in `dcn_3_5_0_offset.h`, outside this chunk.
- The higher-level register-list macros that decide which fields are actually stored in DCN35 structures are outside this chunk, mainly in DCN35 resource headers and reused DCN30/DCN31/HPO stream encoder headers.
- Hardware semantics beyond field names, such as allowed enum values for mux selections, stream type, payload size, memory power states, CRC start/end events, and DP PHY test-pattern modes, are not defined in this generated mask slice.
