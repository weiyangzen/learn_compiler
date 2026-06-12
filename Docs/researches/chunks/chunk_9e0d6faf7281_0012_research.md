# Chunk Research: chunk_9e0d6faf7281_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_sh_mask.h`  
Line range: 27480-29939

## Scope

This chunk is a generated AMD DCN 2.1.0 ASIC register field header slice. It contains only preprocessor constants for MMIO register bit fields: `<REGISTER>__<FIELD>__SHIFT` bit positions and `<REGISTER>__<FIELD>_MASK` masks. There are no C functions, structs, enums, calls, branches, loops, locks, or direct register accesses in this range.

The requested slice starts in the middle of the OTG0 timing-generator address block at `OTG0_OTG_V_SYNC_A_CNTL`. It then contains the remainder of OTG0, complete OTG1 and OTG2 timing-generator blocks, and the first OTG3 horizontal timing fields. The line range ends at the `//OTG3_OTG_V_TOTAL` comment before the `OTG3_OTG_V_TOTAL` field macros.

## APIs And Exports

The exported API surface is a global C preprocessor macro namespace. These macros are consumed with companion register-offset/base-index headers and AMD display register helper macros to compose, mask, read, write, or poll fields in OPTC/OTG MMIO registers.

Macro families visible in this chunk include:

- Partial `OTG0_*` field macros from vertical sync polarity through `OTG0_OTG_SPARE_REGISTER`.
- Complete `OTG1_*` field macros under `addressBlock: dce_dc_optc_otg1_dispdec`.
- Complete `OTG2_*` field macros under `addressBlock: dce_dc_optc_otg2_dispdec`.
- Partial `OTG3_*` field macros under `addressBlock: dce_dc_optc_otg3_dispdec`, limited to `OTG3_OTG_H_TOTAL`, `OTG3_OTG_H_BLANK_START_END`, `OTG3_OTG_H_SYNC_A`, `OTG3_OTG_H_SYNC_A_CNTL`, and `OTG3_OTG_H_TIMING_CNTL`.

The repeated OTG instances expose the same generated field layout with instance-specific prefixes. A complete OTG instance in this slice covers timing, sync, trigger, flow control, stereo, master enable, blanking, interlace, status counters, snapshot, interrupt, update-lock, double-buffer, color, CRC, static-screen, global sync/update, GSL, dynamic refresh, DSC start, pipe update, and spare register fields.

## Register Groups

The partial OTG0 tail starts after the earlier vertical timing definitions. Visible OTG0 groups include:

- Vertical sync polarity, trigger A/B source routing, polarity, edge detection, delay, occurrence, clear, and manual trigger fields.
- Force-count-now controls, flow-control source/polarity/granularity/status, stereo force/status/control, AV sync frame/line counters, and core `OTG_CONTROL` enable/status fields.
- Blanking, pipe abort, interlace, pixel data readback, live blank/active/sync status, scan-position counters, frame/VF/HV counters, count reset, and forced next-line vsync controls.
- Snapshot status/control/position/frame fields and interrupt controls for vertical interrupt, vline, vupdate, vblank, and VREADY.
- Update lock, double-buffer control, master enable, blank/black color values and extended color bits.
- Vertical interrupt 0/1/2 position and control fields.
- CRC controls, CRC windows A/B for CRC0/CRC1, CRC data readback for CRC0-CRC3, and CRC signature masks.
- Static-screen detection, 3D structure, GSL vsync gap, master update mode, clock control, VSTARTUP/VUPDATE/VREADY parameters, global sync status, master update lock, GSL control/windows, VUPDATE keepout, global control 0-3, manual trigger/flow controls, range timing update interrupt status, DRR control, request control, DSC start position, pipe update status, and spare register.

OTG1 and OTG2 are complete repetitions of the timing-generator register model. Each complete block includes:

- Horizontal timing: `H_TOTAL`, `H_BLANK_START_END`, `H_SYNC_A`, `H_SYNC_A_CNTL`, and `H_TIMING_CNTL`.
- Vertical timing and dynamic refresh: `V_TOTAL`, `V_TOTAL_MIN`, `V_TOTAL_MAX`, `V_TOTAL_MID`, `V_TOTAL_CONTROL`, `V_TOTAL_INT_STATUS`, `VSYNC_NOM_INT_STATUS`, `V_BLANK_START_END`, `V_SYNC_A`, and `V_SYNC_A_CNTL`.
- Trigger and synchronization inputs: `TRIGA_CNTL`, `TRIGA_MANUAL_TRIG`, `TRIGB_CNTL`, `TRIGB_MANUAL_TRIG`, `FORCE_COUNT_NOW_CNTL`, `FLOW_CONTROL`, `STEREO_FORCE_NEXT_EYE`, `VERT_SYNC_CONTROL`, GSL controls/windows, global sync status, and manual trigger/flow controls.
- Generator operation and status: `OTG_CONTROL`, `BLANK_CONTROL`, `PIPE_ABORT_CONTROL`, `INTERLACE_CONTROL`, `INTERLACE_STATUS`, pixel readback, live status, nominal/current position, frame counters, count control/reset, stereo status/control, snapshot registers, master enable, update locks, double-buffer controls, and clock control.
- Interrupt and event registers: `INTERRUPT_CONTROL`, vertical interrupt 0-2 position/control pairs, range timing update status, pipe update status, and global sync event/status fields.
- Output data and diagnostics: blank/black color registers, CRC controls/windows/results/masks, static-screen detection, 3D structure control, DRR status, request control, DSC start position, and spare register.

The partial OTG3 section only defines the first horizontal timing fields. `OTG3_OTG_V_TOTAL` is only a comment within the chunk; its actual shift/mask macros start after the requested range.

## Control Flow

There is no executable control flow in this header slice. Runtime control flow is implied by downstream display code that uses these macros with MMIO access helpers:

1. Driver code selects an OTG instance and a register address from the matching offset header.
2. A field value is shifted by the `__SHIFT` macro and masked by the `_MASK` macro, or an MMIO read is masked and shifted back into a scalar value.
3. Programming sequences configure timing totals, blank/sync windows, trigger routing, update locks, interrupts, CRC, DRR, and synchronization controls.
4. Status paths poll or read live state such as blank/active/sync status, current scan position, frame counts, interrupt/event status, update pending/taken status, global sync status, and CRC data.
5. Clear or ack fields such as trigger clear, interrupt clear, update-taken clear, and event clear are written according to hardware semantics supplied by the register specification and driver logic, not by this header.

## State

This chunk stores no software state. It describes hardware-backed state in DCN OPTC/OTG MMIO registers.

Important state categories represented by the macros include:

- Timing geometry: horizontal totals, blank start/end, sync start/end, vertical totals/min/max/mid, vertical blank/sync windows, DSC start coordinates, and vertical interrupt positions.
- Enable and mode state: OTG master enable, blank data enable, interlace enable, clock control, master update lock, global update lock, GSL master mode, DRR mode, flow-control mode, request mode, and H timing divide-by-2.
- Synchronization state: trigger source/pipe/polarity, trigger occurrence, force-count-now occurrence, stereo eye/field flags, AV sync counters, global sync VSTARTUP/VUPDATE/VREADY event state, GSL windows, and VUPDATE keepout.
- Runtime status: current blank/active/sync state, current scan position, frame/VF/HV counters, current master-enable state, pipe abort done, current interlace field, snapshot position/frame, update-lock status, flip/DC/cursor update pending or taken bits, and VUPDATE keepout status.
- Interrupt and event state: v-total event, nominal vsync clear/status, vertical interrupt enables/clears/status, range timing update status, global sync status and event clear bits, and pipe update clear bits.
- Diagnostic and output data: pixel readback, blank/black color values, CRC control/window/result/mask fields, static-screen detection frame counters, and spare-register values.

## Dependencies

This header slice depends on the generated AMD register-header convention and is useful only with companion register address definitions, typically the matching DCN 2.1.0 offset/base-index headers for `OTG0`, `OTG1`, `OTG2`, and `OTG3`.

The actual consumers are AMDGPU Display Core register-access code and block-specific OPTC/OTG logic. Those consumers provide:

- The MMIO addresses corresponding to these field macros.
- Register accessor helpers that preserve unrelated bits while applying masks and shifts.
- Legal values for multi-bit fields such as trigger source, pipe select, polarity select, force-count mode, update-lock select, GSL mode, interrupt type, DRR average frame, and manual flow-control select.
- Ordering rules around enabling timing generators, applying double-buffered updates, handling update locks, programming interrupts, and clearing sticky status bits.
- Hardware generation compatibility checks ensuring these DCN 2.1.0 field layouts are used only with matching ASIC blocks.

## Risks

- The chunk begins mid-OTG0, so a report or tool using only this range would miss OTG0 `H_TOTAL`, horizontal blank/sync, horizontal timing control, vertical total/min/max/mid/control, v-total interrupt, nominal vsync, vertical blank, and vertical sync start/end fields defined before line 27480.
- The chunk ends at an OTG3 register comment. `OTG3_OTG_V_TOTAL` has no macros in this range, and most of OTG3 appears in the following chunk.
- Repeated OTG instance layouts invite accidental instance drift. OTG1 and OTG2 appear structurally identical here, and OTG3 begins with the same horizontal fields, but only a full-file or generated-database comparison can confirm every field across all instances.
- Many fields are status, clear, ack, mask, type, pending, or taken bits. The macros do not encode access semantics such as read-only, write-one-to-clear, self-clearing, sticky, or latch-on-update behavior.
- Incorrect masks or shifts in a generated hardware header can silently corrupt adjacent MMIO fields, causing display timing errors, lost interrupts, broken update-lock sequencing, bad CRC reads, incorrect DRR behavior, or display pipeline hangs.
- Field widths do not document legal values, units, or coordinate bases. Timing totals, interrupt positions, GSL windows, keepout offsets, trigger selections, and update-lock selectors require hardware documentation and consuming driver logic.
- Masks use `L`-suffixed integer literals, including high-bit masks such as `0x80000000L` and full-width masks such as `0xFFFFFFFFL`. Consumers should continue to operate on 32-bit register values and avoid signed-long assumptions.

## Unresolved Cross-Chunk References

- Earlier lines in the same source contain the start of the OTG0 address block and the OTG0 timing fields that precede `OTG0_OTG_V_SYNC_A_CNTL`.
- Later lines contain the `OTG3_OTG_V_TOTAL` shift/mask pair and the rest of the OTG3 timing-generator block.
- Companion DCN 2.1.0 register offset/base-index headers are required to bind these shift/mask macros to actual MMIO addresses.
- Driver implementation files outside this generated header are required to resolve field enum values, update ordering, polling loops, interrupt clear behavior, and clock/power prerequisites.
- The generation source for this header is not visible in the chunk, so provenance, reset defaults, access permissions, and hardware-specific errata remain external.
