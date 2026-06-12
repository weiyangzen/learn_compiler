# Chunk Research: chunk_1d9e9da9fbec_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`
Line range: 29921-32388

## Scope

This chunk is a generated DCN 3.0.0 AMD display ASIC register field header slice. It exports C preprocessor constants only: `__SHIFT` bit positions and `_MASK` bit masks for hardware MMIO register fields. There are no functions, structs, inline helpers, executable statements, branches, loops, locks, allocations, or direct register accesses in this range.

The range starts with the complete `ODM5_OPTC_INPUT_SPARE_REGISTER` field pair, then enters `addressBlock: dce_dc_optc_otg0_dispdec`. It fully covers the repeated OTG timing-generator field layouts for `OTG0` and `OTG1`, covers most of `OTG2`, and stops at the first field of `OTG2_OTG_PIPE_UPDATE_STATUS`. The following `OTG3` block starts after this chunk and is outside the requested range.

The visible API surface is a large macro namespace consumed by AMDGPU Display Core register-access code together with companion offset/base-index headers. In this slice there are 2,141 `#define` lines: 1,071 shift macros and 1,070 mask macros. The one unpaired visible shift is caused by the chunk ending in the middle of `OTG2_OTG_PIPE_UPDATE_STATUS`.

## Exported APIs and Macro Families

- `ODM5_OPTC_INPUT_SPARE_REGISTER__OPTC_INPUT_SPARE_REG_{SHIFT,MASK}` exposes the final spare register field for ODM/OPTC input instance 5. Its companion address block and most ODM5 fields are in the preceding chunk.
- `OTG0_*` and `OTG1_*` are complete timing-generator macro families for the first two display timing instances. They include matching `__SHIFT` and `_MASK` constants for each visible field.
- `OTG2_*` repeats the same timing-generator family through `OTG2_OTG_DSC_START_POSITION`, then begins `OTG2_OTG_PIPE_UPDATE_STATUS` with only `OTG_FLIP_PENDING__SHIFT` visible before the chunk boundary.

The complete `OTG0` and `OTG1` sets cover these register groups:

- Core timing: `OTG_H_TOTAL`, horizontal blank start/end, horizontal sync A start/end/polarity/composite/cutoff, horizontal timing divide mode, vertical total/min/max/mid, vertical total control, vertical blank start/end, vertical sync A start/end/polarity/mode, and nominal vsync/v-total interrupt status.
- Trigger and count controls: trigger A/B source selection, pipe select, polarity, resync bypass, edge detection, frequency, delay, occurrence/clear, manual trigger, force-count-now mode/check/source/status/clear, flow-control source/polarity/granularity/status, count control/reset, and manual force-vsync-next-line.
- Generator enable and status: `OTG_CONTROL`, `OTG_MASTER_EN`, `OTG_STATUS`, scan position, nominal vertical position, frame count, vertical-field count, horizontal/vertical count readback, interlace enable/status, and pixel data readback.
- Stereo and 3D: stereo force next eye, stereo status, stereo control, vertical sync control, 3D structure control, frame-packing line count, stereo polarity, field/eye status, and stereo-mode/source selections.
- Snapshot and interrupts: snapshot status/control/position/frame, interrupt control, vertical interrupt 0/1/2 position and controls, vstartup/vupdate/vready parameters, and global sync status/event/clear/status bits.
- Update locking and double buffering: update lock, double-buffer control, master update mode, master update lock, global control 0-4, vupdate keepout, GSL control/windowing, manual trigger/flow control, and pipe update status fields.
- Color and CRC: blank data color and extended color components, CRC control, CRC control 2, CRC0/CRC1 windows and data readback, CRC2/CRC3 data readback, CRC signal mask controls, static-screen control, and blank/static/CRC status fields.
- Clock, DRR, DSC, and spare state: clock control, dynamic refresh rate timing interrupt status, v-total reach range, v-total change limit, DRR trigger window/control, M constant DTO phase/modulo, request control, DSC start position, pipe update status, and spare register.

The `OTG2` set is structurally the same as `OTG0` and `OTG1` up to the chunk boundary. Visible `OTG2` groups include timing, trigger, flow, stereo, interlace, status/readback, snapshot, interrupt, update-lock, color, CRC, static-screen, GSL/global sync, DRR, DTO, request control, and DSC start position fields. Its pipe-update status register is incomplete in this chunk.

## Control Flow and Programming Model

This header has no executable control flow. The control flow is implicit in how driver code elsewhere composes register values from these bit definitions:

- Timing programming uses horizontal and vertical total/blank/sync fields, then status fields report current scan position and counters.
- Dynamic refresh rate programming uses `OTG_V_TOTAL_MIN`, `OTG_V_TOTAL_MAX`, `OTG_V_TOTAL_MID`, `OTG_V_TOTAL_CONTROL`, `OTG_DRR_TIMING_INT_STATUS`, `OTG_DRR_V_TOTAL_REACH_RANGE`, `OTG_DRR_V_TOTAL_CHANGE`, `OTG_DRR_TRIGGER_WINDOW`, and `OTG_DRR_CONTROL`.
- Interrupt handling uses status, clear, mask, ack, and type fields such as v-total event status, nominal vsync clear, vertical interrupt controls, global sync status, and DRR timing interrupt status. The header exposes bit layout only; write-one-to-clear or ack sequencing must be supplied by hardware docs and driver code.
- Update synchronization uses update locks, double-buffer controls, master update modes, global control registers, GSL windows, vupdate keepout, and pipe-update pending/status fields. The names imply that callers lock or stage updates before changing timing-sensitive registers.
- CRC capture uses `OTG_CRC_CNTL`, `OTG_CRC_CNTL2`, CRC window controls, CRC data readback, and CRC signal masks. The likely flow is configure source/window/mask, enable capture, then read CRC data/status.
- Trigger flows use trigger A/B controls and manual trigger registers to route internal or external events into timing-generator behavior. Occurred and clear fields expose event status.

All three OTG instances are represented by repeated macro names with instance prefixes. Consumers generally select the proper register address for an instance from a companion offset header, then apply the matching shift/mask macros from this file.

## State Represented

The chunk describes hardware state fields, not software variables. Major state categories include:

- Display timing state: horizontal total, horizontal blanking, sync windows, vertical total, vertical blanking, vertical sync windows, and timing divider/update mode.
- DRR and v-total state: min/max/mid totals, event active periods, forced lock-on-event, masked v-total updates, DRR average-frame state, last-used v-total, reach ranges, and change limits.
- Interrupt state: v-total event occurred/int/ack/mask, nominal vsync state/clear, vertical interrupt 0-2 generation and status, global vstartup/vupdate/vready event and no-lock status, and DRR timing/v-total-reach interrupt bits.
- Trigger and flow-control state: trigger sources, pipe selects, polarity selections/status, edge-detect controls, frequency/delay, manual triggers, force-count-now occurrence, and flow-control input status.
- Generator lifecycle state: master enable, disable/start point controls, field number control/polarity, current master-enable state, out mux, interlace enable/current field, blanking status, frame counters, vertical field counters, and current scan coordinates.
- Stereo and 3D state: forced next eye, stereo enable/source/sync mode, stereo field capture, sync output line, stereo status, and 3D structure fields.
- Snapshot/readback state: pixel data readback, snapshot status/control/position/frame, status position, nominal vertical position, and current HV count.
- Update and synchronization state: update lock, double-buffer enable/update mode/pending status, master update lock/status, global update lock controls, manual flow/trigger controls, GSL membership/master mode/window/check delays, vupdate keepout, and pipe update pending/status fields.
- Color and CRC state: blank data color components, extended color bits, CRC enable/window/data/masks, CRC continuous mode, CRC readback selections, CRC global swap lock fields, and static-screen detection/frame counters.
- Clock, DTO, DSC, and spare state: clock enable/on/gate state, DTO phase/modulo, request mode for horizontal duplicate, DSC start X/line, and spare register contents.

The `OTG0` and `OTG1` state descriptions are complete within this chunk. `OTG2` state is complete through DSC start position but the final pipe-update status register lacks most of its visible field macros until the next line range.

## Dependencies and Consumers

This file depends only on the C preprocessor and the generated AMD register naming convention. It does not include other files in this chunk and does not declare data types.

Practical consumers are AMDGPU Display Core code paths that use register helper macros to read, update, or poll hardware fields. Those consumers need matching DCN 3.0.0 register address definitions from companion generated headers, typically offset/base-index headers under the same `asic_reg/dcn` family. The shift/mask macros here are insufficient alone because they do not identify MMIO addresses, register instances, register access width, reset defaults, enum values, or legal programming sequences.

The repeated `OTG0`, `OTG1`, and `OTG2` blocks depend on external instance-selection logic. A caller must pair an `OTGx_*` field macro with the corresponding `OTGx_*` register address. Cross-instance reuse must be careful because the field layouts appear intentionally aligned, but the prefix still binds the macro to a particular generated register name.

## Risks

- The chunk starts at a tail field for ODM5. Any report or generated tooling that treats this chunk as a complete ODM5 description would miss the ODM5 data-source, format, width, clock, and memory fields in the previous chunk.
- The chunk ends mid-register at `OTG2_OTG_PIPE_UPDATE_STATUS`. Only `OTG_FLIP_PENDING__SHIFT` is visible; its mask and the other pipe-update fields are in the following chunk. This explains the one shift/mask count mismatch.
- Status, clear, ack, mask, and interrupt-type bits are adjacent in many registers. Incorrect use can miss interrupts, clear events unintentionally, or leave events masked.
- Update-lock, double-buffer, global-sync, and GSL fields imply timing-sensitive sequencing. The header does not document when fields latch, which writes are double buffered, or which updates require vblank/vupdate windows.
- Multi-bit fields expose widths but not valid enum values. Source selectors, polarity modes, sync modes, CRC selections, DRR modes, and global-control selectors require external documentation or driver constants.
- Repeated instance blocks invite copy/paste assumptions. `OTG0`, `OTG1`, and `OTG2` look structurally aligned in this chunk, but any consumer-generated table should verify against the complete file and companion offset headers.
- Mask and shift drift in this generated header would directly affect MMIO bit composition. A bad constant can corrupt adjacent timing bits and cause display blanking, unstable refresh behavior, lost interrupts, invalid CRC capture, or synchronization failures.

## Unresolved Cross-Chunk References

- The preceding chunk contains the rest of the `ODM5` OPTC input register field set and the address block context that leads into the visible spare register.
- The following chunk contains the rest of `OTG2_OTG_PIPE_UPDATE_STATUS`, then continues with `OTG2_OTG_SPARE_REGISTER` and the `OTG3` timing-generator block.
- Other chunks of this file are needed to compare all OTG instances, especially whether `OTG3`, `OTG4`, or later instances preserve the same field layout as `OTG0-2`.
- Companion DCN 3.0.0 offset/base-index headers are needed to map these field macros to actual MMIO register addresses.
- Driver source outside this generated header is needed to resolve semantic questions: valid enum values, timing units, write-clear behavior, update-lock sequencing, clock/power prerequisites, interrupt enable policy, and reset defaults.
