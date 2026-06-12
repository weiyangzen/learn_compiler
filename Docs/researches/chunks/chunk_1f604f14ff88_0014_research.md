# Chunk Research: chunk_1f604f14ff88_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`
Line range: 32786-35338

## Scope

This chunk is a middle slice of the generated DCN 4.2.0 shift/mask header. It defines C preprocessor constants for hardware register bitfields, using the generated naming form:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

The range is data-only header content. It contains no functions, structs, enums, inline helpers, conditionals, loops, or executable statements. The visible content spans 2,121 `#define` lines: 1,062 shift macros and 1,059 mask macros. The mismatch is caused by the requested line boundaries starting and ending inside register groups.

Major visible address blocks include OPP output buffer, OPP pipe, OPP pipe CRC, FMT, DPG, OPP top, DSCRM DSC forwarding, DC performance monitor, ODM input, OTG0 timing-generator, and the first half of OTG1 timing-generator bit definitions.

## APIs And Data Defined

The public API surface is the macro namespace consumed by AMD display register-table code. Each macro supplies either a bit offset or bit mask for packing, extracting, or updating a hardware register field.

Visible OPP/FMT/DPG definitions include:

- Tail of `DPG1_DPG_COLOUR_B_CB`, plus `DPG1_DPG_OFFSET_SEGMENT` and `DPG1_DPG_STATUS`.
- `OPPBUF1`, `OPPBUF2`, and `OPPBUF3` output-buffer controls for active width, display segmentation, overlap pixels, pixel repetition, 3D parameters, dummy color data, padded segment pixels, and double-buffer pending state.
- `OPP_PIPE1`, `OPP_PIPE2`, and `OPP_PIPE3` pipe control bits for clock enable/on state and digital bypass.
- `OPP_PIPE_CRC1`, `OPP_PIPE_CRC2`, and `OPP_PIPE_CRC3` CRC controls, masks, and result registers for A/R/G/B/C channels.
- `FMT2` and `FMT3` formatter fields for component clamp bounds, dynamic expansion, pixel encoding, subsampling, color clamp format, bit-depth truncation, spatial and temporal dithering, random seeds, side-by-side stereo active width, 4:2:0 memory power, and 4:2:2 edge pixel control.
- `DPG2` and `DPG3` display-pattern-generator fields for enable/mode, dynamic range, bit depth, active dimensions, ramp controls, generated colors, segment offsets, and double-buffer status.
- `OPP_TOP_CLK_CONTROL` and `OPP_ABM_CONTROL` fields for OPP clock gating/status and ABM backlight PWM selection.
- `DSCRM0` through `DSCRM3` DSC forward configuration fields for enabling DSC forwarding, selecting OPP pipe source, double-buffer pending state, and enable status.

Visible monitoring and ODM definitions include:

- `DC_PERFMON14_*` fields for selecting performance counter events and counted values, run/stop modes, interrupt enable/status/ack bits, counter state selection for counters 0-7, report count, high/low counter values, and read selectors.
- `ODM0` through `ODM3` input controls for soft reset, underflow interrupt/status/clear bits, double-buffer pending state, source segment selection, DSC data format and bytes per pixel, segment and slice widths, input clock gating, memory selection/status, and spare registers.
- `ODM0_OPTC_RSMU_UNDERFLOW` is present only for ODM0 in this range; ODM1-ODM3 expose the regular underflow threshold and input controls but not an RSMU-specific underflow register in this slice.

Visible OTG definitions include nearly all of `OTG0` and the first portion of `OTG1`:

- Horizontal and vertical timing totals, blanking, sync parameters, v-total min/max/mid, v-total control, v-count stop controls, nominal vsync status, and vblank windows.
- Trigger A/B controls, manual triggers, force-count-now controls, stereo force/status/control, OTG enable/control, deep low-power control, frame sync, interlace control/status, pixel readback, status counters, count reset, and manual vsync force.
- Snapshot controls, interrupt controls, update lock, double-buffer control, master enable, vertical interrupt 0/1/2 positions and controls.
- CRC controls for four CRC lanes, CRC windows, CRC data outputs, AES CRC output, CRC signature masks, and CRC window readback registers.
- Static-screen control, 3D structure control, GSL vsync-gap/control/window fields, master update mode/lock, clock control, vstartup/vupdate/vready parameters, global sync status, global control registers, DRR timing interrupt/status/control fields, DTO constants, request/update status, p-state, encryption, and spare register fields.
- `OTG1` is visible from `OTG1_OTG_H_TOTAL` through the first five `OTG1_OTG_3D_STRUCTURE_CONTROL` shift fields; the masks and final `F_COUNT` shift for that register are outside the requested range.

## Control Flow

There is no runtime control flow in this chunk. The macros affect control flow indirectly through generated register access tables and field helper macros.

The usual consuming flow is:

1. A DCN 4.2 source file includes `dcn_4_2_0_sh_mask.h` together with the matching offset header.
2. Register-list macros paste a register name and field name into these `__SHIFT` and `_MASK` symbols.
3. Hardware helper macros use the shift/mask pair to encode field values before MMIO writes or to extract fields after MMIO reads.
4. Higher-level display code uses those helpers while programming OPP, FMT, DPG, ODM, OTG, CRC, performance monitor, DSC forwarding, interrupt, and timing-generator state.

Because the macros are generated compile-time constants, a wrong value does not create local C control-flow changes, but it can cause later hardware programming branches to observe wrong status bits or write incorrect field values.

## State And Data Effects

This chunk has no mutable software state and performs no direct I/O. Its constants describe hardware MMIO bit layouts.

Consumer-visible hardware state includes:

- OPP output buffering, pipe clocks, bypass controls, DSC forwarding, ABM clock routing, and OPP pipe CRC capture/result state.
- Formatter state such as clamp bounds, truncation, spatial/temporal dithering, random seeds, pixel encoding, 4:2:0/4:2:2 handling, stereo width, and low-power memory controls.
- DPG test-pattern state, including generated colors, resolution controls, ramp behavior, and segment offsets.
- DC performance-monitor state, including event selection, run/stop policy, counter states, interrupt status/ack bits, and high/low sampled counter values.
- ODM input state for segmentation, source selection, DSC output formatting, clock gating, memory selection, and underflow reporting.
- OTG timing-generator state for scan timing, vertical interrupts, update locks, double-buffering, CRC windows/results, static-screen detection, stereo/3D, global sync, GSL, DRR, p-state, encryption, and status readback.

Several fields represent write-one/clear, status, pending, or enable bits by convention in their names, for example `*_CLEAR`, `*_STATUS`, `*_PENDING`, `*_INT_EN`, `*_INT_STATUS`, and `*_ACK`. Correct mask/shift values are therefore stateful contracts with hardware even though the header itself is static data.

## Dependencies

- Direct known include users for this generated DCN 4.2.0 mask header include:
  - `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn42.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn42/irq_service_dcn42.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn42/hw_factory_dcn42.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn42/hw_translate_dcn42.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn42/dcn42_clk_mgr.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn42/dcn42_resource.c`
- The matching offset header, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_offset.h`, supplies the register addresses paired with these field layouts.
- Display code commonly consumes these symbols through token-pasting macros such as `SF(...)`, `SRI(...)`, `REG_FIELD(...)`, or generation-specific register-list macros. Exact macro spelling is part of the API.
- Runtime MMIO access depends on AMD DC register helpers such as read/write/update wrappers and the resource tables that bind offsets, shifts, and masks to hardware blocks.
- Adjacent generated ASIC headers for nearby DCN versions are useful for comparison but are not substitutes; this file is the DCN 4.2.0 register-field contract.

## Risks And Invariants

- Exact generated values are the key invariant. Changing a single shift or mask can silently corrupt MMIO field programming even when compilation succeeds.
- Shift and mask pairs must stay aligned. A correct field requires both macros to describe the same bit range; this range contains partial register groups at both boundaries, so chunk-local pair counts are not expected to match.
- Token-pasting consumers require exact names. Renaming `OTG0_OTG_GLOBAL_SYNC_STATUS__VUPDATE_EVENT_CLEAR_MASK` or changing instance prefixes such as `FMT2`/`FMT3`, `OPPBUF1`/`OPPBUF2`/`OPPBUF3`, or `OTG0`/`OTG1` can break builds or misbind register tables.
- Repeated instance blocks are intentionally similar but instance-specific. Copying an instance prefix incorrectly can compile while programming the wrong pipe, formatter, ODM segment, or timing generator.
- Some masks occupy high bits such as `0x80000000L`, and many full-register fields use `0xFFFFFFFFL`. Consumers must use unsigned-width-safe operations when combining masks and shifted values.
- Status and clear fields can be behaviorally sensitive. Misprogramming fields named `*_CLEAR`, `*_ACK`, `*_INT_STATUS`, `*_DOUBLE_BUFFER_PENDING`, or `*_UPDATE_LOCK` can lose interrupts, leave stale pending state, or disturb timing updates.
- OTG timing fields control display scanout. Incorrect values can affect vblank/vupdate sequencing, DRR timing, global sync lock, CRC capture, stereo/3D selection, or static-screen detection.
- Generated formatting and ordering are not executable requirements, but they are useful review aids. Manual edits should avoid reformatting large unrelated regions because it obscures generated-register diffs.

## Unresolved Cross-Chunk References

- Lines before 32786 contain the start of `DPG1_DPG_COLOUR_B_CB`, including the corresponding shift macros. This chunk begins with only the two mask macros for that register.
- Lines after 35338 contain the rest of `OTG1_OTG_3D_STRUCTURE_CONTROL`, including `OTG_3D_STRUCTURE_F_COUNT__SHIFT` and all masks for the register.
- Later chunks are needed for the remainder of `OTG1` after 3D structure control and any subsequent OTG/OPTC blocks in this generated header.
- The source generator or register database that produced these constants is not visible in this chunk, so hardware-authoritative reasons for field widths, reserved gaps, and instance-specific omissions remain external.
- The matching offset header and DCN 4.2 resource/register-list code are required to map these field definitions to absolute MMIO addresses and to identify which subset is used on each ASIC configuration.
