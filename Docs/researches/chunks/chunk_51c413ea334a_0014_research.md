# Chunk Research: chunk_51c413ea334a_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h`
Line range: 32487-34949

## Scope

This chunk is a generated-style AMD DCN 2.0 register field shift/mask header segment. It contains only preprocessor constants and register-block comments; it does not define C functions, structs, enums, global storage, or executable logic.

The requested range starts partway through the `dce_dc_optc_otg2_dispdec` address block at `OTG2_OTG_V_BLANK_START_END`, completes the visible remainder of the `OTG2` output timing generator field definitions, covers complete `OTG3` and `OTG4` output timing generator field groups, and ends in the early `OTG5` timing setup fields at `OTG5_OTG_V_TOTAL_MIN`.

## APIs And Data Defined

The exported API surface is the macro namespace for DCN 2.0 OTG register fields. Each register field uses the generated convention:

- `<REGISTER>__<FIELD>__SHIFT` for the bit offset.
- `<REGISTER>__<FIELD>_MASK` for the field mask.

The chunk covers repeated OTG instance prefixes: `OTG2_`, `OTG3_`, `OTG4_`, and the beginning of `OTG5_`. These instances expose equivalent field layouts for separate output timing generator pipes, with the requested range containing:

- Timing geometry fields: horizontal total/blank/sync, vertical total/min/max/mid, vertical blank, vertical sync, horizontal divide-by-two timing, vertical total control, nominal vsync, and dynamic refresh rate related values.
- Trigger and synchronization fields: `TRIGA`, `TRIGB`, manual trigger controls, trigger source/pipe/polarity/delay/status/clear fields, force-count-now controls, manual force-vsync-next-line, vertical sync control, flow control, global sync status, GSL control/windows/vsync gap, and manual flow control.
- OTG enable and scanout controls: master enable, control/status, blank control, pipe abort, interlace control/status, count reset/control, master update mode, update lock, double-buffer control, global control registers, and vupdate keepout.
- Status and readback fields: current blank/active/sync/update status, horizontal/vertical counters, nominal vertical position, frame/VF/HV counts, pixel data readback, snapshot status/position/frame, update-lock status, pipe update status, and spare register fields.
- Stereo and 3D fields: stereo force-next-eye, stereo status/control, 3D structure control, stereo sync/eye flags, field-number and stereo-select status bits.
- Interrupt and event fields: vertical interrupt 0/1/2 position/control, v-total event status, nominal-vsync interrupt status, global sync event status, range timing update status, interrupt masks/types/clear/ack/status fields, and event-occurrence fields.
- CRC and test/diagnostic fields: CRC control, CRC window A/B X/Y controls, CRC0/1/2/3 data fields, CRC signature masks, static screen control, DSC start position, and request control.
- Color fill fields: blank data color and black color low/high-extension fields for RGB/CrCb/Y channels.
- Clock/update parameter fields: OTG clock enable/status, vstartup/vupdate/vready parameter fields, master update lock controls, global update lock enable, update-lock double-buffer coordinates, and DCCG vupdate mode.

The constants are field-layout definitions only. Paired register address constants live outside this chunk, typically in the corresponding DCN 2.0 offset header.

## Control Flow

There is no runtime control flow in this chunk. Inclusion of the header makes macros available to C translation units; all sequencing is imposed by callers that perform MMIO register reads, writes, and read/modify/write operations.

The visible field groups imply common external control flows:

- Timing programming sets total, blank, sync, polarity, interlace, and master-enable fields for a selected OTG instance.
- Dynamic refresh and vtotal adjustment code uses `V_TOTAL_MIN`, `V_TOTAL_MAX`, `V_TOTAL_MID`, `V_TOTAL_CONTROL`, `DRR_CONTROL`, and associated event/interrupt status fields.
- Synchronization code configures trigger sources, manual triggers, force-count-now events, GSL windows, master update locks, and global control/update-lock fields across one or more OTG pipes.
- Interrupt handlers or polling paths read event/status bits and acknowledge/clear fields such as vtotal events, nominal-vsync events, vertical interrupts, global sync events, range timing updates, trigger occurrences, force-count-now, and pipe update status.
- Diagnostics and validation code can program CRC windows, read CRC data/signature fields, capture snapshots, and read pixel/status counters.

The macros themselves do not encode the required ordering, locking, or polling loops for those flows.

## State And Data Effects

The chunk has no C storage and no direct side effects. Its state model is hardware MMIO state represented by bit positions and masks.

When consumed by AMDGPU/DC register access code, these fields affect or observe hardware state:

- `*_MASTER_EN`, `*_CONTROL`, `*_BLANK_CONTROL`, `*_PIPE_ABORT_CONTROL`, and `*_INTERLACE_CONTROL` fields can change timing-generator operation and display scanout behavior.
- `*_UPDATE_LOCK`, `*_DOUBLE_BUFFER_CONTROL`, `*_MASTER_UPDATE_*`, `*_GLOBAL_CONTROL*`, and `*_VUPDATE_KEEPOUT` fields coordinate double-buffered register updates and update-lock timing.
- `*_INT_*`, `*_EVENT_*`, `*_CLEAR`, `*_ACK`, and `*_MSK` fields affect interrupt masking, event acknowledgement, and status reporting.
- `*_TRIG*`, `*_FORCE_COUNT_NOW*`, `*_FLOW_CONTROL*`, `*_GSL*`, and `*_GLOBAL_SYNC_STATUS` fields participate in cross-pipe synchronization and trigger routing.
- `*_STATUS*`, `*_COUNT*`, `*_SNAPSHOT*`, `*_PIXEL_DATA_READBACK*`, and `*_PIPE_UPDATE_STATUS` expose current hardware timing, counters, pending/taken update status, and readback data.
- `*_CRC*`, `*_STATIC_SCREEN_CONTROL`, `*_3D_STRUCTURE_CONTROL`, `*_DSC_START_POSITION`, and color fill fields affect diagnostics, static-screen detection, 3D/stereo behavior, compression start positioning, and generated blank/black pixel values.

Access type, reset values, write-one-to-clear behavior, and valid enumerated values are not present in this mask header.

## Dependencies

This chunk depends structurally on the rest of `dcn_2_0_0_sh_mask.h` for the include guard and adjacent generated definitions. It also depends on the paired DCN 2.0 register offset definitions, especially `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_offset.h`, for the actual OTG register addresses.

Direct include sites for `dcn/dcn_2_0_0_sh_mask.h` in this source snapshot include:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/gmc_v10_0.c`
- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn20.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn20/irq_service_dcn20.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn20/hw_factory_dcn20.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn20/dcn20_resource.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn20/dcn20_clk_mgr.c`

The exact `OTG2_`/`OTG3_`/`OTG4_`/`OTG5_` macro names from this chunk may be consumed through generated register lists or higher-level register-field helper macros rather than direct textual references in implementation files. The chunk itself declares no helper functions and imports no kernel APIs.

## Risks And Invariants

- The chunk boundaries split repeated register groups. `OTG2` begins before line 32487, while `OTG5` continues after line 34949. A per-file merge must include adjacent chunks for complete instance definitions.
- Field masks and shifts must remain paired exactly. A wrong bit offset or mask width can silently program the wrong MMIO bits.
- OTG instance prefixes are semantically important. `OTG2`, `OTG3`, `OTG4`, and `OTG5` describe distinct timing generator instances and should not be collapsed unless the consuming code intentionally indexes equivalent hardware blocks.
- Many fields are write-sensitive: clear/ack bits, update-lock controls, master-enable controls, pipe abort, trigger clear/manual trigger, force-vsync/force-count controls, and interrupt masks/types can affect live display state.
- The header does not document reserved bits, reset values, clock/power prerequisites, or whether status bits are sticky, read-only, write-one-to-clear, or level-triggered.
- Generated mask headers and offset headers must come from the same register database and ASIC generation. Mixing DCN 2.0 masks with another generation's offsets can corrupt register programming.
- Several field names include hardware spelling such as `OCCURED`; consumers must use the exact generated names despite spelling inconsistencies.

## Unresolved Cross-Chunk References

- The start of the `OTG2` address block is before this chunk, including `OTG2_OTG_H_TOTAL`, horizontal blank/sync/control fields, vertical total/min/max/mid fields, `OTG2_OTG_V_TOTAL_CONTROL`, `OTG2_OTG_V_TOTAL_INT_STATUS`, and `OTG2_OTG_VSYNC_NOM_INT_STATUS`.
- The rest of the `OTG5` address block is after this chunk, beginning with `OTG5_OTG_V_TOTAL_MAX` and continuing through the same OTG trigger, status, interrupt, CRC, update-lock, GSL, global-control, DRR, DSC, pipe-update, and spare-register families visible for `OTG3` and `OTG4`.
- Earlier chunks are needed to confirm whether `OTG0` and `OTG1` have identical field layouts and whether the `OTG2` prefix is part of a larger repeated pattern.
- Later chunks are needed to confirm the full `OTG5` layout and any following address blocks.
- Register address macros are outside this file in the paired offset header.
- Actual register access helpers, instance-selection tables, locking rules, interrupt dispatch, and hardware sequencing are defined outside the requested range.
