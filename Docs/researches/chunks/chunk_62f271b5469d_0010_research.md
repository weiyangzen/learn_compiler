# Chunk Research: chunk_62f271b5469d_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_sh_mask.h`
Line range: 22613-25084

## Scope

This chunk is a generated-style C preprocessor register-field table for AMD DCN 1.0 display timing generator blocks. It contains `#define` constants for field shifts and bit masks, not executable functions or types. The visible API surface is the macro namespace used by lower-level AMDGPU/DC display code to pack, unpack, set, clear, and poll hardware register fields.

The chunk starts in the middle of `OTG1_OTG_VERT_SYNC_CONTROL`: line 22613 defines only `OTG1_OTG_VERT_SYNC_CONTROL__OTG_AUTO_FORCE_VSYNC_MODE_MASK`, while the related `__SHIFT` macros and earlier masks are in the previous chunk. It then covers the tail of the `OTG1` block, complete `OTG2` and `OTG3` mask/shift blocks, and the beginning of `OTG4`, ending inside `OTG4_OTG_STEREO_CONTROL`.

## API Surface

The exported macros follow the pattern:

- `<INSTANCE>_<REGISTER>__<FIELD>__SHIFT`
- `<INSTANCE>_<REGISTER>__<FIELD>_MASK`

The chunk contains 2140 `#define` entries. The instance prefixes visible here are `OTG1`, `OTG2`, `OTG3`, and `OTG4`; the source comments also identify address blocks for `dce_dc_optc_otg2_dispdec`, `dce_dc_optc_otg3_dispdec`, and `dce_dc_optc_otg4_dispdec`.

Major register groups covered:

- Timing geometry: `H_TOTAL`, `H_BLANK_START_END`, `H_SYNC_A`, `H_SYNC_A_CNTL`, `H_TIMING_CNTL`, `V_TOTAL`, `V_TOTAL_MIN`, `V_TOTAL_MAX`, `V_TOTAL_MID`, `V_TOTAL_CONTROL`, `V_BLANK_START_END`, `V_SYNC_A`, and `V_SYNC_A_CNTL`.
- Trigger and flow control: `TRIGA_CNTL`, `TRIGB_CNTL`, manual trigger registers, `FORCE_COUNT_NOW_CNTL`, `FLOW_CONTROL`, `TRIG_MANUAL_CONTROL`, and `MANUAL_FLOW_CONTROL`.
- OTG enable/status/counting: `CONTROL`, `MASTER_EN`, `BLANK_CONTROL`, `PIPE_ABORT_CONTROL`, `INTERLACE_CONTROL`, `INTERLACE_STATUS`, `FIELD_INDICATION_CONTROL`, pixel readback, status position/frame/count registers, count reset, and vertical sync force control.
- Stereo and 3D fields: `STEREO_FORCE_NEXT_EYE`, `STEREO_STATUS`, `STEREO_CONTROL`, and `3D_STRUCTURE_CONTROL`.
- Snapshot and interrupt fields: `SNAPSHOT_STATUS`, `SNAPSHOT_CONTROL`, `SNAPSHOT_POSITION`, `SNAPSHOT_FRAME`, `INTERRUPT_CONTROL`, `VERTICAL_INTERRUPT0/1/2_*`, `V_TOTAL_INT_STATUS`, `VSYNC_NOM_INT_STATUS`, `RANGE_TIMING_INT_STATUS`, and `GLOBAL_SYNC_STATUS`.
- Update, lock, and synchronization: `UPDATE_LOCK`, `DOUBLE_BUFFER_CONTROL`, `MASTER_UPDATE_LOCK`, `MASTER_UPDATE_MODE`, `GLOBAL_CONTROL0..3`, `VSTARTUP_PARAM`, `VUPDATE_PARAM`, `VREADY_PARAM`, `VUPDATE_KEEPOUT`, `GSL_CONTROL`, `GSL_WINDOW_X/Y`, and `GSL_VSYNC_GAP`.
- Test, color, CRC, and static screen support: test pattern controls/parameters/color, blank and black data color registers, CRC control/window/data/signature mask registers, and static-screen interrupt/status/override fields.
- DRR and spare fields: `DRR_CONTROL`, `REQUEST_CONTROL`, and `SPARE_REGISTER` appear for the completed OTG instance blocks.

## Control Flow

There is no C control flow in this chunk. Runtime behavior is implicit in how clients use these macros with AMD register access helpers:

- Writers combine a value with the matching `__SHIFT` and `MASK` to update a specific bit field in a memory-mapped hardware register.
- Readers mask and shift register values to derive hardware state such as current blanking, frame count, CRC data, update pending bits, interrupt status, stereo eye state, or clock/busy state.
- Clear/acknowledge fields such as `*_CLEAR`, `*_ACK`, and `*_EVENT_CLEAR` imply write-to-clear or write-to-ack hardware actions, but the exact semantics are defined by the DCN register programming model and caller code outside this header.
- Update-lock and double-buffer fields imply sequencing constraints: caller code can lock updates, stage timing or 3D/blanking changes, poll pending/status bits, and release or force updates at synchronized positions.

## State

The macros describe hardware register state, not software-owned state. Visible state categories include:

- Timing counters and geometry, including horizontal/vertical totals, blanking windows, sync windows, nominal vertical position, frame count, vertical field count, and combined HV count.
- Interrupt/event state with enable, mask, type, occurred, pending, status, clear, and ack bits.
- Synchronization state for VSTARTUP, VUPDATE, VREADY, global sync lock, global swap lock windows, and master update locks.
- Display output state such as master enable, current blank state, interlace field state, stereo current eye, stereo sync output, static screen status, and clock/reset/busy state.
- Diagnostic state for CRC windows/data/signatures, pixel readback, test patterns, snapshots, and spare registers.

## Dependencies

This chunk depends on surrounding generated register metadata:

- Register address macros are not present here; callers need companion offset/address headers to pair these field masks with actual register addresses.
- Include guards, file-level naming conventions, and earlier/later instance sections live outside this chunk.
- Downstream AMD DC/DM register helpers likely expect the exact macro spelling and suffix conventions. The visible macros are data definitions consumed by preprocessor metaprogramming and register-field helper macros rather than by direct function calls.

## Risks

- The chunk boundaries split logical registers. `OTG1_OTG_VERT_SYNC_CONTROL` begins before this chunk, and `OTG4_OTG_STEREO_CONTROL` continues after it. Any per-chunk consumer must merge adjacent chunks before treating these register definitions as complete.
- The data is highly repetitive across OTG instances. Manual edits are risky because a one-bit mask or shift mismatch across `OTG2`, `OTG3`, and `OTG4` would be hard to notice in review and could corrupt hardware programming.
- Field names are part of a generated ABI-like interface for driver code. Renaming or normalizing apparent typos such as `OCCURED` in `*_EVENT_OCCURED*` would break existing references if callers use the generated spelling.
- Several masks cover high bits, including `0x80000000L` and full-width `0xFFFFFFFFL`. Callers must use unsigned-width-safe register operations to avoid signed overflow or sign-extension surprises in intermediate expressions.
- Some fields have action semantics suggested by names (`CLEAR`, `ACK`, `RESET`, `SOFT_RESET`, `PIPE_ABORT`, `FORCE_*`). Incorrect read-modify-write behavior in callers can accidentally clear latched events or trigger hardware actions.

## Unresolved Cross-Chunk References

- Lines before 22613 contain the earlier `OTG1_OTG_VERT_SYNC_CONTROL` fields needed to complete the register started before this chunk.
- Lines after 25084 contain the remaining `OTG4_OTG_STEREO_CONTROL` fields, including at least the final stereo enable mask, and likely continue the rest of the `OTG4` register family.
- Whole-file synthesis should compare the repeated OTG instance layouts against adjacent chunks to confirm whether `OTG1`, `OTG2`, `OTG3`, and `OTG4` are intentionally identical or whether instance-specific omissions are caused only by chunk boundaries.
- Register address definitions and consumers are outside this file chunk; the final merged report should connect these masks to the companion DCN 1.0 address headers and the AMD display register access call sites.
