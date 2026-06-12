# Chunk Research: chunk_4b7a37a7eb9b_0017

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`
Line range: 39798-42185

## Scope

This chunk is a generated-style slice of the DCN 3.6.0 register shift/mask header. It defines bit-field position macros for display audio formatter, metadata engine, video packet generator, and DisplayPort AUX register blocks. There are no C functions, structs, enums, storage objects, conditionals, or executable statements in this range.

The range contains 2,173 `#define` lines: 1,090 `__SHIFT` macros and 1,083 mask macros across 168 visible register names. The apparent shift/mask mismatch is caused by chunk boundaries: the range begins on the mask half of `AFMT1_AFMT_RAMP_CONTROL2` and ends inside `DP_AUX2_AUX_INTERRUPT_CONTROL` before that register's mask definitions.

## APIs And Data Defined

The exported API is a set of preprocessor constants named as:

- `<INSTANCE>_<REGISTER>__<FIELD>__SHIFT`: bit offset for a field.
- `<INSTANCE>_<REGISTER>__<FIELD>_MASK`: bit mask for the same field.

Major register families visible in this chunk:

- Partial `AFMT1` tail: ramp decrement, IEC 60958 channel numbers, audio CRC result/status, audio packet control, infoframe control, audio source select, and AFMT memory power fields.
- Complete `AFMT2`, `AFMT3`, and `AFMT4` audio formatter blocks for `dce_dc_dio_dig2_afmt_afmt_dispdec`, `dig3`, and `dig4`. Each defines ACP/VBI packet control, audio layout/channel/stream-id controls, audio infoframe words, IEC 60958 channel-status fields, CRC control/result, ramp/test controls, runtime status, packet control, audio source selection, and memory power fields.
- `DME0` through `DME4` blocks: `DME_CONTROL` fields for metadata engine enablement, HUBP requestor selection, stream type, double-buffer pending/taken/disable flags, missed-transmission status and clear; plus `DME_MEMORY_CONTROL` memory power fields.
- `VPG0` through `VPG4` blocks: generic packet indexed access/data fields, frame-update and immediate-update bits for generic packet slots 0-14 plus pending bits, generic lock/conflict status, VPG memory power, ISRC indexed data, and MPEG infoframe fields.
- Complete `DP_AUX0` and `DP_AUX1` blocks: AUX control, software transaction control/status/data, link-service status/data, arbitration control, interrupt controls, DPHY TX/RX controls and status, GTC sync control/error/controller/status, and PHY wake controls.
- Start of `DP_AUX2`: control, software control, arbitration control, and the beginning of interrupt-control shift definitions.

The macro values are literal hex constants with a trailing `L`, matching the style of AMD ASIC register headers and intended for use by register-field helper macros in the display driver.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is register database order:

1. Finish the previously-open `AFMT1` block.
2. Define `AFMT2`, `AFMT3`, and `AFMT4`.
3. Alternate `DMEn` and `VPGn` blocks for DIG instances 0-4.
4. Define `DP_AUX0` and `DP_AUX1`.
5. Start `DP_AUX2`.

Runtime sequencing is implicit in the field names rather than expressed here. Consumers are expected to program fields such as enable bits, double-buffer update bits, interrupt ack/mask bits, AUX software-go bits, reset/reset-done bits, and status polling fields in the correct hardware order.

## State And Data Effects

This header has no direct state effects. It does not read or write registers by itself.

When included by AMDGPU display code, these constants describe hardware state fields that can be read, written, polled, or acknowledged:

- AFMT state includes audio enable/HBR status, FIFO overflow, audio-enable-change status, channel layout, IEC 60958 metadata, audio CRC, ramp-test values, and AFMT memory power state.
- DME state includes metadata engine enablement, requestor routing to HUBP, double-buffer state, missed metadata transmission, and DME memory power state.
- VPG state includes indexed packet payload storage, generic packet update/pending bits, conflict/lock status, ISRC/MPEG payload bytes, and VPG memory power state.
- DP AUX state includes transaction ownership/arbitration, software and link-service request/done/error status, hot-plug disconnect/error conditions, reply byte counts, DPHY timing/calibration/status, GTC sync lock/error status, interrupt mask/ack bits, and PHY wake handshakes.

Incorrect constants here would not fail at compile time if names still match, but could cause consumer register helpers to update the wrong bits within otherwise correct MMIO addresses.

## Dependencies

Visible and inferred dependencies:

- The matching offset header, `dcn_3_6_0_offset.h`, supplies register addresses for the register names whose fields are defined here.
- AMD display register helper macros consume paired `__SHIFT` and `_MASK` definitions to build field updates and extracts.
- DCN 3.6 display code depends on the instance naming convention (`AFMTn`, `DMEn`, `VPGn`, `DP_AUXn`) to select the correct per-link/per-DIG register set.
- Hardware register generation data is an external dependency. This file alone does not prove that a field is writable, read-only, write-one-to-clear, reserved, or safe to modify outside prescribed sequencing.
- Related driver code and hardware documentation define timing and ordering requirements for AUX transactions, interrupt acking, metadata double-buffering, VPG packet updates, and AFMT audio packet programming.

## Risks And Invariants

- Boundary risk: line 39798 is only `AFMT1_AFMT_RAMP_CONTROL2__AFMT_RAMP_INC_COUNT_MASK`; its matching shift macro and register comment are before this chunk.
- Boundary risk: the chunk ends after `DP_AUX2_AUX_INTERRUPT_CONTROL__AUX_GTC_SYNC_LOCK_DONE_ACK__SHIFT`; the remaining interrupt-control shifts and all masks for this register are after this range.
- The one-to-one shift/mask pairing is an important generated-header invariant. Most registers in the middle of the chunk have paired definitions, but the first and last visible registers are incomplete because of the requested line boundaries.
- Instance blocks are highly repetitive. A generation error in one instance, such as `AFMT3` or `VPG4`, can be hard to see because only the instance prefix changes while field layouts remain nearly identical.
- `AUX_ARB_CONTROL` deliberately has aliases where request and pending fields share the same shift and mask, for example `AUX_SW_USE_AUX_REG_REQ` and `AUX_SW_PENDING_USE_AUX_REG_REQ`. A naive duplicate-field detector may report these as errors even though they appear intentional in the generated map.
- Several fields are status/ack/control pairs with similar names, such as `*_INT`, `*_ACK`, and `*_MASK`. Confusing these in consuming code can leave interrupts stuck, clear status unexpectedly, or mask needed events.
- AFMT, DME, and VPG update fields include pending/double-buffer semantics. Incorrect use of a shift/mask may lead to stale packet metadata, missed metadata transmissions, or packet updates at the wrong frame boundary.
- DP AUX status registers contain many protocol error bits. Incorrect masks can make driver polling misclassify timeouts, HPD disconnects, partial bytes, invalid starts/stops, NACKs, or reply byte counts.
- `SPARE_0` and `SPARE_1` are exposed in AUX control blocks but should be treated cautiously by consumers unless hardware documentation says they are meaningful for DCN 3.6.

## Unresolved Cross-Chunk References

- Earlier `AFMT1` definitions are before this range, including the start of `dce_dc_dio_dig1_afmt_afmt_dispdec` and the missing shift for `AFMT1_AFMT_RAMP_CONTROL2__AFMT_RAMP_INC_COUNT`.
- Later `DP_AUX2` definitions are after this range, including the rest of `DP_AUX2_AUX_INTERRUPT_CONTROL`, status/data/DPHY/GTC/PHY wake registers, and likely subsequent AUX instances.
- File-level license text, include guards, earlier address blocks, later address blocks, and the final `#endif` are outside this chunk.
- Offset values for all named registers must be resolved from the companion offset header; this chunk only supplies bit positions and masks.
- Actual behavior of writable, read-only, sticky, write-one-to-clear, and reserved fields must be resolved from consumer code or hardware documentation, not from this macro-only slice.
