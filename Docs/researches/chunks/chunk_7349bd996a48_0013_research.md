# Chunk Research: chunk_7349bd996a48_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_sh_mask.h`
Line range: 30075-32549

## Scope

This chunk is part of a generated AMD DCN 3.1.6 ASIC register shift/mask header. It contains no functions, structs, runtime branches, or data objects. Its API surface is the preprocessor macro namespace used by AMD display driver code to compose, extract, and test hardware register bitfields.

The visible range starts with the tail of the `ODM3_OPTC_*` input block, then covers:

- The full `dce_dc_optc_otg0_dispdec` block from `OTG0_OTG_H_TOTAL` through `OTG0_OTG_SPARE_REGISTER`.
- The full `dce_dc_optc_otg1_dispdec` block from `OTG1_OTG_H_TOTAL` through `OTG1_OTG_SPARE_REGISTER`.
- Most of the `dce_dc_optc_otg2_dispdec` block from `OTG2_OTG_H_TOTAL` through `OTG2_OTG_SPARE_REGISTER`.
- The beginning of `dce_dc_optc_otg3_dispdec`, stopping inside `OTG3_OTG_H_SYNC_A_CNTL` after the `OTG_H_SYNC_A_POL` shift definition.

## APIs And Macro Contract

Each register field is exposed as paired macros with the pattern:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

The `_SHIFT` value gives the bit offset of a field within the register. The `_MASK` value gives the already-positioned bit mask, usually with an `L` suffix. Consumers normally combine these with register access helpers elsewhere in the AMDGPU/DC display stack, for example by shifting a field value and masking it before a write, or by masking and shifting a readback value.

The small ODM tail defines:

- `ODM3_OPTC_INPUT_CLOCK_CONTROL` fields for input clock gate disable, enable, and clock-on status.
- `ODM3_OPTC_MEMORY_CONFIG` fields for memory selection and memory selection status.
- `ODM3_OPTC_INPUT_SPARE_REGISTER` as a full 32-bit spare field.

The OTG blocks define a repeated timing-generator contract for multiple display pipes. The visible `OTG0`, `OTG1`, and `OTG2` blocks are structurally equivalent, with the pipe number embedded in every macro name. The start of `OTG3` indicates the same repetition continues into the next chunk.

Major register families in each complete OTG block include:

- Horizontal and vertical timing: `H_TOTAL`, `H_BLANK_START_END`, `H_SYNC_A`, `H_SYNC_A_CNTL`, `H_TIMING_CNTL`, `V_TOTAL`, `V_TOTAL_MIN`, `V_TOTAL_MAX`, `V_TOTAL_MID`, `V_TOTAL_CONTROL`, `V_BLANK_START_END`, `V_SYNC_A`, and `V_SYNC_A_CNTL`.
- Dynamic refresh and vtotal events: `V_TOTAL_INT_STATUS`, `DRR_TIMING_INT_STATUS`, `DRR_V_TOTAL_REACH_RANGE`, `DRR_V_TOTAL_CHANGE`, `DRR_TRIGGER_WINDOW`, and `DRR_CONTROL`.
- Trigger and flow control: `TRIGA_CNTL`, `TRIGA_MANUAL_TRIG`, `TRIGB_CNTL`, `TRIGB_MANUAL_TRIG`, `FORCE_COUNT_NOW_CNTL`, `FLOW_CONTROL`, `TRIG_MANUAL_CONTROL`, and `MANUAL_FLOW_CONTROL`.
- Main OTG enable/status: `OTG_CONTROL`, `OTG_MASTER_EN`, `OTG_CLOCK_CONTROL`, `OTG_STATUS`, `STATUS_POSITION`, `NOM_VERT_POSITION`, `STATUS_FRAME_COUNT`, `STATUS_VF_COUNT`, `STATUS_HV_COUNT`, `COUNT_CONTROL`, and `COUNT_RESET`.
- Interlace, stereo, and 3D state: `INTERLACE_CONTROL`, `INTERLACE_STATUS`, `STEREO_FORCE_NEXT_EYE`, `STEREO_STATUS`, `STEREO_CONTROL`, and `3D_STRUCTURE_CONTROL`.
- Snapshot and interrupt handling: `SNAPSHOT_STATUS`, `SNAPSHOT_CONTROL`, `SNAPSHOT_POSITION`, `SNAPSHOT_FRAME`, `INTERRUPT_CONTROL`, and vertical interrupt position/control registers 0, 1, and 2.
- CRC capture and readback: `CRC_CNTL`, `CRC_CNTL2`, CRC0/CRC1 window A/B X/Y controls, CRC0-CRC3 data registers, and CRC signature masks.
- Global synchronization and update locking: `VSTARTUP_PARAM`, `VUPDATE_PARAM`, `VREADY_PARAM`, `GLOBAL_SYNC_STATUS`, `MASTER_UPDATE_LOCK`, `GSL_CONTROL`, `GSL_WINDOW_X`, `GSL_WINDOW_Y`, `VUPDATE_KEEPOUT`, and `GLOBAL_CONTROL0` through `GLOBAL_CONTROL4`.
- Display compression and pending update status: `DSC_START_POSITION`, `PIPE_UPDATE_STATUS`, and `REQUEST_CONTROL`.
- Catch-all/debug storage: `SPARE_REGISTER`.

## Control Flow

There is no executable control flow in this chunk. The only sequencing is textual and generated:

1. Finish the `ODM3_OPTC_*` input register masks.
2. Emit one address block comment for OTG0 and all field macros for that OTG instance.
3. Repeat the same logical register layout for OTG1.
4. Repeat the same logical register layout for OTG2.
5. Begin the same logical register layout for OTG3, but stop before that instance is complete.

Downstream control flow is indirect. Driver source that programs an OTG pipe will select a pipe-specific macro set, compute field values from these masks and shifts, then perform register reads/writes through AMD display register helpers. This header does not perform those reads/writes itself.

## State Represented

The macros describe hardware state fields rather than C state. Important state categories visible in this range are:

- Timing geometry: total, blanking, sync start/end, vstartup, vupdate, vready, horizontal division, and DSC start position fields.
- Enable and liveness state: `OTG_MASTER_EN`, current master-enable state, clock enable/gate/reset/on/busy fields, and output mux fields.
- Event and interrupt state: event occurred, interrupt status, clear/ack/mask/type fields for vtotal-min events, nominal vsync, force-vsync-next-line, snapshot, trigger, GSL vsync gap, VSTARTUP/VUPDATE/VREADY, and DRR timing events.
- Pending update state: double-buffer update pending bits for timing, DRR, 3D, vstartup, DSC position, plus pipe update pending bits for flips, DC register updates, cursor updates, and vupdate keepout.
- Synchronization/update-lock state: master update lock, update lock status, GSL enable/master mode/check/force delay, global update lock enable, vupdate keepout, and update selection fields.
- Display readback/diagnostic state: pixel data readback, current counters, frame counters, CRC windows, CRC data, CRC signature masks, static-screen state, and spare registers.
- Stereo/interlace/3D state: field selection, field polarity, stereo enable, current eye, stereo sync output, 3D structure enable, and frame count reset/pending state.

Field widths are implied by the masks. Common widths include 1-bit booleans, 2-bit/3-bit selectors, 10-bit or 15-bit timing coordinates, 16-bit packed halves, 24-bit frame counts, 31-bit counters, and full 32-bit spare/DTO fields.

## Dependencies

This chunk depends on the surrounding generated register ecosystem:

- Address definitions for the corresponding `OTGx_*` and `ODM3_*` registers are expected in related `dcn_3_1_6` offset/header files. This file only supplies shifts and masks, not register addresses.
- Call sites are expected to use AMD DC register access helpers/macros that know how to combine `__SHIFT` and `_MASK` definitions with typed register names.
- The repeated `OTG0`, `OTG1`, `OTG2`, and `OTG3` naming implies an external pipe-selection layer that maps logical timing generators to hardware instances.
- Hardware semantics for each field come from the DCN 3.1.6 register specification; this chunk encodes only bit layout, not legal values, reset values, ordering constraints, or side effects.

## Risks And Invariants

The main correctness risk is silent register corruption from an incorrect shift/mask pair. Because these macros are compile-time constants and usually feed low-level register writes, a one-bit error can affect display timing, interrupts, update locks, CRC capture, or clock/reset behavior without producing a compiler error.

Important invariants visible in this range:

- Every field should have a matching shift and mask macro. Some simple one-field registers have only one pair, while multi-field registers have one pair per field.
- For packed start/end registers, the low field typically starts at bit 0 and the high field at bit 16, with masks such as `0x00007FFF` and `0x7FFF0000`.
- Repeated OTG instances should remain bit-for-bit equivalent unless the hardware intentionally differs by pipe. In this chunk, OTG0, OTG1, and OTG2 largely share the same field layout.
- Status/clear/ack/mask fields are closely named; mistakes such as using a clear mask where an interrupt mask is required would be semantically valid C but wrong for hardware behavior.
- Many top-bit fields use masks such as `0x80000000L`. Code that treats these as signed `long` on 32-bit builds could be sensitive if not routed through the driver's normal unsigned register helpers.
- Names with embedded `MASK` in the field name, such as `OTG_SET_V_TOTAL_MIN_MASK`, produce macro names ending in `_MASK_MASK`. These are intentional generated names but easy to misread in manual audits.

## Unresolved Cross-Chunk References

- The chunk begins mid-file after earlier ODM/OPTC material. The source of the `ODM3` block and any preceding `ODM0`-`ODM2` definitions are outside this range.
- Register address macros for all fields are outside this chunk and must be correlated with companion offset headers or earlier/later sections of this generated header set.
- The `OTG3` block is only partially visible. Its `H_SYNC_A_CNTL` mask definitions and all later OTG3 registers continue in the next chunk.
- Later chunks likely continue the same repetition for additional OTG instances or related DCN blocks; whole-file research should verify that all repeated instances have complete and expected field parity.
- The actual driver call sites that consume these masks are outside this header. Confirming semantic use requires cross-referencing AMD display code that programs OTG timing, global sync lock, DRR, CRC, interrupts, and DSC start positioning.
