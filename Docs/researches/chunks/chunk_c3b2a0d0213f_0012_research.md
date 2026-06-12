# Chunk Research: chunk_c3b2a0d0213f_0012

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`
Line range: 27743-30221

## Scope

This chunk is part of a generated AMD DCN 3.1.5 ASIC register shift/mask header. It contains C preprocessor `#define` constants only; there are no functions, types, runtime branches, or executable statements in this range. The constants form the bitfield API used by display driver code to pack and unpack 32-bit MMIO register fields for OPTC/OTG display timing blocks.

The range contains 2,138 `#define` entries: 1,066 `__SHIFT` constants and 1,072 `_MASK` constants. It spans the tail of the `OTG0` block, complete `OTG1` and `OTG2` blocks, and the beginning/middle of `OTG3`:

- `OTG0`: partial block, continuing in the middle of `OTG0_OTG_CRC_CNTL` masks and running through `OTG0_OTG_SPARE_REGISTER`.
- `OTG1`: complete `dce_dc_optc_otg1_dispdec` address block from `OTG1_OTG_H_TOTAL` through `OTG1_OTG_SPARE_REGISTER`.
- `OTG2`: complete `dce_dc_optc_otg2_dispdec` address block from `OTG2_OTG_H_TOTAL` through `OTG2_OTG_SPARE_REGISTER`.
- `OTG3`: partial `dce_dc_optc_otg3_dispdec` address block from `OTG3_OTG_H_TOTAL` through the first mask of `OTG3_OTG_STATIC_SCREEN_CONTROL`.

## APIs and Register Fields

The public surface in this chunk is the macro naming contract:

- `OTG<n>_<REGISTER>__<FIELD>__SHIFT` gives the bit offset for a field.
- `OTG<n>_<REGISTER>__<FIELD>_MASK` gives the aligned bit mask for the same field.
- Register comments such as `//OTG1_OTG_CRC_CNTL` group the field constants, while `// addressBlock: dce_dc_optc_otg1_dispdec` introduces an instance-specific OTG block.

The complete `OTG1` and `OTG2` groups expose the same register families:

- Timing geometry: `OTG_H_TOTAL`, `OTG_H_BLANK_START_END`, `OTG_H_SYNC_A`, `OTG_H_SYNC_A_CNTL`, `OTG_H_TIMING_CNTL`, `OTG_V_TOTAL`, `OTG_V_TOTAL_MIN`, `OTG_V_TOTAL_MAX`, `OTG_V_TOTAL_MID`, `OTG_V_BLANK_START_END`, `OTG_V_SYNC_A`, and `OTG_V_SYNC_A_CNTL`.
- Dynamic refresh and v-total control: `OTG_V_TOTAL_CONTROL`, `OTG_V_TOTAL_INT_STATUS`, `OTG_DRR_TIMING_INT_STATUS`, `OTG_DRR_V_TOTAL_REACH_RANGE`, `OTG_DRR_V_TOTAL_CHANGE`, `OTG_DRR_TRIGGER_WINDOW`, and `OTG_DRR_CONTROL`.
- Trigger and force-count controls: `OTG_TRIGA_CNTL`, `OTG_TRIGA_MANUAL_TRIG`, `OTG_TRIGB_CNTL`, `OTG_TRIGB_MANUAL_TRIG`, `OTG_FORCE_COUNT_NOW_CNTL`, `OTG_TRIG_MANUAL_CONTROL`, and `OTG_MANUAL_FLOW_CONTROL`.
- Master/output and scan state: `OTG_CONTROL`, `OTG_MASTER_EN`, `OTG_CLOCK_CONTROL`, `OTG_MASTER_UPDATE_MODE`, `OTG_MASTER_UPDATE_LOCK`, `OTG_UPDATE_LOCK`, `OTG_DOUBLE_BUFFER_CONTROL`, `OTG_GLOBAL_CONTROL0` through `OTG_GLOBAL_CONTROL4`, `OTG_PIPE_UPDATE_STATUS`, and `OTG_SPARE_REGISTER`.
- Status/readback counters: `OTG_STATUS`, `OTG_STATUS_POSITION`, `OTG_NOM_VERT_POSITION`, `OTG_STATUS_FRAME_COUNT`, `OTG_STATUS_VF_COUNT`, `OTG_STATUS_HV_COUNT`, `OTG_COUNT_CONTROL`, `OTG_COUNT_RESET`, pixel readback registers, snapshot status/control/position/frame registers, and vertical interrupt status/control registers.
- Stereo and interlace: `OTG_STEREO_FORCE_NEXT_EYE`, `OTG_STEREO_STATUS`, `OTG_STEREO_CONTROL`, `OTG_INTERLACE_CONTROL`, `OTG_INTERLACE_STATUS`, and `OTG_3D_STRUCTURE_CONTROL`.
- CRC and validation: `OTG_CRC_CNTL`, `OTG_CRC_CNTL2`, CRC window controls for CRC0/CRC1, CRC data registers for CRC0 through CRC3, and CRC signature masks.
- Static screen, global sync, GSL, DSC, DTO, and request helpers: `OTG_STATIC_SCREEN_CONTROL`, `OTG_GLOBAL_SYNC_STATUS`, `OTG_GSL_CONTROL`, `OTG_GSL_WINDOW_X`, `OTG_GSL_WINDOW_Y`, `OTG_GSL_VSYNC_GAP`, `OTG_VSTARTUP_PARAM`, `OTG_VUPDATE_PARAM`, `OTG_VREADY_PARAM`, `OTG_VUPDATE_KEEPOUT`, `OTG_DSC_START_POSITION`, `OTG_M_CONST_DTO0`, `OTG_M_CONST_DTO1`, and `OTG_REQUEST_CONTROL`.

Most coordinate and timing fields use 15-bit masks such as `0x00007FFFL` or `0x7FFF0000L`. Several vertical update/startup fields use 10-bit or 16-bit masks. Status/control registers use single-bit fields for enable/status/clear semantics and small multi-bit fields for mode, select, polarity, frequency, or pending state. DTO phase/modulo and spare registers use full 32-bit masks.

## Control Flow

There is no C control flow in this chunk. The implicit control flow is in how downstream code combines these constants:

1. Select an OTG instance-specific register field macro, for example `OTG1_OTG_V_TOTAL__OTG_V_TOTAL_MASK`.
2. Shift a raw field value by the matching `__SHIFT` amount.
3. Mask it with the matching `_MASK`.
4. Write or read the backing MMIO register through AMD DC register access helpers defined elsewhere.

Interrupt-like registers in this chunk expose the state machine hooks that runtime code will drive: event occurred, interrupt status, clear/ack, mask, and interrupt type fields appear for v-total, vertical interrupt, global sync, static screen, and DRR timing status. The clear/ack bits are declarative here; actual write-one-to-clear or read-modify-write behavior must be confirmed in users or hardware documentation outside this chunk.

## State and Data Model

The chunk defines static compile-time constants. It does not allocate storage or own mutable state. Runtime state represented by the macros belongs to the hardware OTG blocks:

- Timing state: horizontal/vertical totals, blanking windows, sync positions, startup/update/ready offsets, and DSC start position.
- Synchronization state: vstartup/vupdate/vready events, global update/master update lock, GSL windows, GSL vsync gap, and double-buffer pending fields.
- Scanout status: current horizontal/vertical position, active/blank/sync flags, frame counters, field/eye state, and snapshot positions.
- Event and interrupt state: vertical interrupt lines, v-total min events, static-screen interrupts, DRR timing update/reach events, force-vsync/force-count occurrences, and CRC one-shot pending bits.
- Validation/readback state: pixel data readbacks, CRC data registers, CRC window selection, and signature masks.

`OTG1` and `OTG2` are internally symmetric in this chunk, with 339 shift and 339 mask definitions each. `OTG0` is incomplete at the front of the range, so it shows more masks than shifts in this slice. `OTG3` is incomplete at the end of the range, so it shows more shifts than masks in this slice.

## Dependencies

These macros depend on the generated register naming and bit layout conventions used by the AMD display core. They are intended to be consumed with the corresponding register offset header and the display core register-access helper macros/functions, not used as standalone logic.

Important external dependencies visible by convention but not defined in this chunk:

- Register address definitions for the same OTG instances, likely in a paired `dcn_3_1_5_offset.h` or nearby ASIC register header.
- Driver helpers that pair field masks and shifts for read/modify/write operations.
- Higher-level DCN/OPTC code that maps logical timing generators to OTG0, OTG1, OTG2, and OTG3.
- Hardware specifications defining legal field values and side effects for status, clear, ack, pending, update-lock, CRC, DRR, GSL, stereo, and static-screen controls.

## Risks

- Boundary split risk: the chunk starts after the `OTG0_OTG_CRC_CNTL` shift definitions and after some of its masks. Any generated documentation or validator that assumes every register group in the chunk is complete will misinterpret `OTG0_OTG_CRC_CNTL`.
- Boundary split risk at the end: `OTG3_OTG_STATIC_SCREEN_CONTROL` is only partially present; only its shifts and first mask are in this slice. The remaining masks and following `OTG3` registers are cross-chunk.
- Copy/paste symmetry risk: OTG instance blocks are highly repetitive. A single wrong prefix, shift, or mask would compile cleanly but target the wrong bitfield for one pipeline.
- Mask/shift pairing risk: consumers must use the matching `__SHIFT` and `_MASK` for the same instance/register/field. Mixing `OTG1` masks with `OTG2` register offsets or using an adjacent field's shift would not be caught by the preprocessor.
- Side-effect risk: fields named `CLEAR`, `ACK`, `STATUS`, `PENDING`, and `OCCURRED` imply hardware side effects or latched state. This header does not encode access type, reset value, or write semantics.
- Width/range risk: many fields have non-obvious widths, such as 15-bit coordinate fields, 10-bit vupdate width/DSC line fields, 24-bit frame counts, and full 32-bit DTO fields. Runtime code must validate inputs before shifting.
- Signedness/type risk: constants use an `L` suffix. On unusual compilation targets where `long` width differs, consumers should still treat these as 32-bit register masks through the existing driver types.

## Unresolved Cross-Chunk References

- The opening `OTG0_OTG_CRC_CNTL` register group is incomplete in this chunk. Its comment and its earlier `__SHIFT` definitions, including `OTG_CRC_EN`, `OTG_CRC_DUAL_LINK_EN`, and other leading masks, are in the previous chunk.
- The `OTG0` address-block introduction and its earlier timing/control/status register definitions are in the previous chunk.
- `OTG3_OTG_STATIC_SCREEN_CONTROL` continues in the next chunk with the remaining masks after `OTG_STATIC_SCREEN_EVENT_MASK_MASK`.
- The rest of the `OTG3` address block after static-screen control, including later 3D/GSL/global/DRR/DTO/request/DSC/update/spare register groups, is in the next chunk.
- The paired register offset macros and any higher-level AMD display code that interprets these bitfields are outside this chunk.
