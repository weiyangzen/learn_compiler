# Chunk Research: chunk_e04cf0352dcd_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`  
Line range: 29616-32158

## Scope

This chunk is a generated DCN 3.1.4 ASIC register field mask header slice. It exports C preprocessor constants only: `__SHIFT` bit offsets and `_MASK` bit masks for display-engine MMIO register fields. There are no functions, structs, function calls, branches, loops, locks, or direct register accesses in this line range.

The range starts in the middle of the `CM3_CM_SHAPER_RAMB_REGION_30_31` mask list, continues through the remaining visible CM3 color-management/shaper and 3D LUT fields, then covers DPP3 performance-monitor fields, OPP/FMT/DPG/OPPBUF/OPP pipe/pipe-CRC instances 0-3, OPP top and DSCRM instances 0-3, an OPP performance-monitor block, ODM/OPTC input instances 0-3, a full `OTG0` timing-generator field set, and the beginning of `OTG1` through part of `OTG1_OTG_TRIGA_CNTL`.

## Exported APIs and Macro Families

- The file-level API is the macro namespace itself. Each register field is represented by a shift constant and a mask constant named as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`, with cases where the hardware field name already includes `MASK` producing names such as `CM3_CM_3DLUT_READ_WRITE_CONTROL__CM_3DLUT_WRITE_EN_MASK_MASK` and `OTG*_OTG_V_TOTAL_CONTROL__OTG_SET_V_TOTAL_MIN_MASK_MASK`.
- `CM3_*` macros at lines 29616-29695 expose the tail of color-management instance 3. Visible fields include shaper RAMB region 30/31 masks, complete shaper RAMB region 32/33 offsets and segment counts, shaper/HDR 3D LUT memory power force/disable/status fields, 3D LUT mode/size/current mode, 3D LUT index/data/30-bit data controls, RAM select/read/write controls, output normalization and RGB output offset/scale fields, and test-debug index/data fields.
- `DC_PERFMON13_*` macros at lines 29698-29835 describe the DPP3 display performance monitor. The fields cover per-counter event/value selection, increment mode, hardware control and run-enable modes, count-off controls, restart and interrupt enable, active state, counter-control selectors, counted-value type, hardware stop selectors, counter-state selectors for counters 0-7, global perfmon state/report count/count-off interrupt controls, clock/run-enable start/stop selection, per-counter interrupt status/ack bits, and high/low counter-value readback.
- `FMT0_*` through `FMT3_*` macros define formatter instances 0-3. Each instance exposes clamp lower/upper values for R/G/B, dynamic expansion enable/mode, formatter control fields for stereo override, spatial dither frame counter behavior, pixel encoding, subsampling mode/order, CbCr bit-reduction bypass, double-buffer pending status, bit-depth/truncation/spatial and temporal dither controls, dither random seeds and RGB/YCbCr offsets, clamp enable/color format, side-by-side stereo active width, 4:2:0 map-memory power state, and 4:2:2 left-edge extra pixel count.
- `DPG0_*` through `DPG3_*` macros describe display pattern generator instances 0-3. Visible fields include enable, mode, dynamic range, bit depth, vertical/horizontal resolution selectors, field polarity, ramp offsets/increments, active dimensions, two-color R/G/B or Cr/Y/Cb values, X offset and segment width, and double-buffer pending status.
- `OPPBUF0_*` through `OPPBUF3_*` macros cover output-pixel-processor buffer controls: active width, display segmentation, overlap pixel count, pixel repetition, double-buffer pending, 3D vactive spacing, dummy RGB data, and padded-pixel count.
- `OPP_PIPE0_*` through `OPP_PIPE3_*` macros provide OPP pipe clock and bypass controls: clock enable, clock-on status, and digital bypass enable.
- `OPP_PIPE_CRC0_*` through `OPP_PIPE_CRC3_*` macros define OPP pipe CRC controls and readback registers. They include CRC enable/continuous enable, stereo and interlace modes, pixel/source selection, one-shot pending status, CRC mask, and result readback fields for A/R/G/B/C components.
- `OPP_TOP_CLK_CONTROL` and `OPP_ABM_CONTROL` at lines 30796-30816 expose top-level OPP clock-gating disables/status/test clock fields and ABM pipe source select.
- `DSCRM0_*` through `DSCRM3_*` at lines 30817-30864 define DSC forward configuration for four instances: forward enable, OPP pipe source select, double-buffer update pending, and forward enable status.
- `DC_PERFMON14_*` at lines 30865-31002 defines the OPP-side performance monitor with the same general counter-control, state, interrupt, clock/run-enable, and value-readback shape as `DC_PERFMON13_*`.
- `ODM0_*` through `ODM3_*` at lines 31003-31246 describe OPTC input/ODM instances. Each instance exposes input soft reset, underflow interrupt enable/type/status/clear/current status, double-buffer pending, number of input/output segments, segment source selects, data format and DSC mode, DSC bytes per pixel, segment and DSC slice widths, input clock gate/enable/status bits, memory select/status, and spare register fields.
- `OTG0_*` at lines 31247-32047 is a full timing-generator instance field set. It includes H/V totals, blanking and sync timing, sync polarity and divide controls, dynamic refresh rate min/max/mid V-total controls, V-total and nominal-vsync interrupts, trigger A/B routing and manual trigger, force-count-now controls, flow control, stereo and interlace controls/status, pixel readback, current status/position/frame counters, count control/reset, vertical sync control, snapshot controls, interrupt controls, update locks and double-buffer controls, master enable, vertical interrupt positions and controls, CRC controls/windows/data/masks, static-screen control, 3D structure control, global swap-lock/status/control/update-lock fields, clock/startup/update/ready parameters, global update controls, manual trigger/flow controls, DRR timing status/ranges/windows, constant DTO phase/modulo, request control, DSC start position, pipe update status, and spare register state.
- `OTG1_*` begins at line 32050. This chunk includes early OTG1 horizontal/vertical timing, sync controls, V-total dynamic controls and interrupts, nominal-vsync status, vertical blank/sync controls, and the first part of `OTG1_OTG_TRIGA_CNTL`. The range ends after `OTG_TRIGA_FREQUENCY_SELECT_MASK`, before the visible register's delay and clear mask definitions.

## Control Flow and Programming Model

This chunk has no executable control flow. The programming model is implied by the field names and repeated register families:

- Register writers elsewhere combine the matching offset register with these masks and shifts to compose MMIO values, read field values, update selected bits, poll status fields, and acknowledge interrupt/status events.
- Formatter, DPG, OPPBUF, DSCRM, ODM, and OTG fields include several double-buffer pending/update bits. That implies staged programming in which software writes configuration, triggers or waits for hardware update boundaries, then polls pending/status fields before assuming the new state is active.
- CRC blocks follow a configure-arm-read flow: choose source, pixel/stereo/interlace mode, enable one-shot or continuous collection, optionally apply masks/windows, then read result registers.
- Perfmon blocks follow a configure-run-service-read flow: select events/counter modes, enable clocks/run conditions, handle per-counter or count-off interrupts/status/ack bits, and read high/low count values.
- ODM/OPTC input fields imply routing and format setup before enabling a path: segment counts and sources, data/DSC mode, bytes per pixel, width, clock, memory selection, underflow handling, and double-buffer status.
- OTG fields imply the normal timing-generator setup sequence: program scan timing, syncs, DRR parameters, triggers, flow/stereo/interlace behavior, update locks, interrupt positions, CRC windows, and global sync/lock behavior around master enable and update boundaries.

## State Represented

The macros describe hardware register bit layout, not software-owned state. Visible hardware state categories include:

- CM3 color-management state for shaper LUT segmentation, memory power, 3D LUT indexing/data format/RAM selection, 3D LUT output normalization/offset/scale, and test debug access.
- DPP3 and OPP perfmon state for selected events, per-counter configuration, active/counting state, interrupt status/ack, run gating, clock enable, and 32-bit value readback split into high/low registers.
- OPP formatter state for clamp ranges, dynamic expansion, pixel encoding/subsampling, bit-depth truncation, spatial and temporal dithering, random seed/offset values, stereo active width, 4:2:0 memory power, and 4:2:2 edge handling.
- Test-pattern/output-buffer/output-pipe state for generated colors and dimensions, ramp parameters, segmentation and overlap, 3D dummy/padding parameters, pipe clock status, digital bypass, and CRC capture/readback.
- DSC forwarding state for four DSCRM instances, including source selection, enable status, and double-buffer pending status.
- ODM input state for four instances, including source routing, segment topology, DSC format parameters, width, clocks, memory select/status, underflow interrupt/status/clear fields, soft reset, and spare state.
- OTG0 timing-generator state for complete scan timing, current scan position and counters, sync and trigger status, flow-control status, stereo/interlace status, update-lock and double-buffer behavior, global synchronization and swap-lock status, DRR state, CRC capture data, static-screen detection, vertical interrupts, DSC start position, and pending flip/DC/cursor update status.
- OTG1 state is only partially represented in this chunk and is limited to early timing, V-total/nominal-vsync interrupt state, and partial trigger-A configuration/status.

## Dependencies and Consumers

This header slice depends only on C preprocessor inclusion and the generated AMD ASIC register-header naming convention. It must be paired with companion DCN 3.1.4 register address/base-index headers, especially the matching offset definitions for `CM3`, `DC_PERFMON13`, `FMT*`, `DPG*`, `OPPBUF*`, `OPP_PIPE*`, `OPP_PIPE_CRC*`, `DSCRM*`, `DC_PERFMON14`, `ODM*`, and `OTG*`.

The expected consumers are AMDGPU Display Core register access helpers and block-specific DC code that pass register offsets plus these masks and shifts into read/modify/write helpers. This chunk does not define enum values for multi-bit fields, valid value ranges, units, reset defaults, write-one-to-clear behavior, required ordering, or power/clock prerequisites.

## Risks

- The line range starts mid-register: `CM3_CM_SHAPER_RAMB_REGION_30_31` has only mask macros visible here, with its comment and shift definitions outside the chunk. A report or generator using only this chunk cannot fully describe that register.
- The line range ends mid-register: `OTG1_OTG_TRIGA_CNTL` includes shifts through `OTG_TRIGA_CLEAR` and masks only through `OTG_TRIGA_FREQUENCY_SELECT`. The delay and clear masks are expected in following lines and are not visible here.
- These constants directly define MMIO bit placement. A wrong mask or shift can corrupt unrelated fields in the same register, causing display timing, routing, clocking, CRC, underflow, or perfmon failures that may be hard to trace.
- Several fields are status, interrupt, ack, clear, or mask bits adjacent to ordinary configuration bits. Callers must preserve unrelated bits and follow the hardware's clear/ack semantics, which are not documented in this header.
- Repeated instance families invite copy/paste or generated-table drift. FMT/DPG/OPPBUF/OPP pipe/CRC instances 0-3, DSCRM0-3, ODM0-3, and OTG0/OTG1 should be compared against hardware specs or adjacent generated chunks before assuming all instances are identical.
- Multi-bit selector fields expose width and position only. Legal values for event selectors, source selectors, data formats, DSC modes, timing divide modes, trigger sources, CRC modes, and DRR parameters must come from other headers, driver code, or hardware documentation.
- Full-register masks such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` rely on unsigned-style MMIO handling. Consumers should avoid signed integer assumptions when composing or testing values.

## Unresolved Cross-Chunk References

- Lines before 29616 contain the beginning of `CM3_CM_SHAPER_RAMB_REGION_30_31` and earlier CM3 shaper RAMB region definitions needed to understand the region sequence from 0 through 31.
- Later lines continue `OTG1_OTG_TRIGA_CNTL` after line 32158 and likely define the missing `OTG_TRIGA_DELAY_MASK` and `OTG_TRIGA_CLEAR_MASK`, then continue the rest of the OTG1 timing-generator block.
- Companion generated offset/base-index headers for DCN 3.1.4 are required to bind these field masks to actual MMIO addresses.
- Driver source outside this header is required to resolve enum meanings, valid timing and width ranges, latch/update sequencing, interrupt clear behavior, clock and power-domain prerequisites, and how these macros are grouped into register tables.
- Adjacent chunks are needed to compare whether OPP/FMT/DPG/CRC/ODM/OTG instance layouts remain consistent before and after instances 0-3 and the partial OTG1 block.
