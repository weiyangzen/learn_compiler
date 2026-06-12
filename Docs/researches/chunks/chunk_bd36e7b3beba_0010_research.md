# Chunk Research: chunk_bd36e7b3beba_0010

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`  
Line range: 19919-22136

## Scope

This chunk is a generated AMD DCN 3.5.0 register shift/mask header segment. It defines C preprocessor constants for packed MMIO register fields, using the generated naming pattern:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

There are no functions, structs, local variables, branches, loops, or executable statements. The API surface is the macro namespace consumed by AMDGPU display code when composing or decoding DCN 3.5.0 register values.

The chunk starts in the middle of `FMT0_FMT_BIT_DEPTH_CONTROL`: earlier shift definitions and the first masks for this register are in the previous chunk. It ends in the middle of `OTG1_OTG_CRC_SIG_RED_GREEN_MASK`: the green shift and both masks continue in the next chunk.

## APIs And Register Families

### OPP/FMT/DPG instances 0-3

Lines 19919-20641 cover the tail of OPP0 and then full repeated groups for OPP/FMT/DPG instances 1-3:

- `FMT0_*` tail: remaining bit-depth-control masks, dither random seeds, clamp control, side-by-side stereo active width, 4:2:0 memory power control, and 4:2:2 left-edge extra-pixel control.
- `FMT1_*`, `FMT2_*`, and `FMT3_*`: clamp lower/upper component fields, dynamic expansion enable/mode, formatter control for stereo sync, spatial dither frame counter setup, pixel encoding, subsampling, CbCr bit reduction bypass, double-buffer pending, truncation, spatial/temporal dithering, FRC selectors, dither seeds, clamp mode, stereo width, map420 memory power, and 422 edge handling.
- `DPG0_*` through `DPG3_*`: display pattern generator enable/mode, dynamic range, bit depth, vertical/horizontal resolution selectors, field polarity, ramp offsets/increments, active dimensions, two-color RGB/YCbCr pattern values, x-offset/segment width, and double-buffer pending status.
- `OPPBUF0_*` through `OPPBUF3_*`: output buffer active width, segmentation, overlap pixels, pixel repetition, double-buffer pending, 3D vactive space sizes, dummy data, and padded segment pixels.
- `OPP_PIPE0_OPP_PIPE_CONTROL` through `OPP_PIPE3_OPP_PIPE_CONTROL`: pipe clock enable, clock-on status, and digital bypass enable.
- `OPP_PIPE_CRC0_*` through `OPP_PIPE_CRC3_*`: CRC control, continuous/stereo/interlace modes, pixel/source selection, one-shot pending, CRC mask, and A/R/G/B/C result fields.

The OPP instance groups are structurally repeated, so consumers usually select the instance through generated register lists and use the matching instance-specific field macros.

### OPP top, ABM, and DSC forward controls

Lines 20642-20689 define shared output-pixel-processing controls:

- `OPP_TOP_CLK_CONTROL`: DISPCLK gate disable fields, test clock select, and ABM0-ABM3 clock-on status bits.
- `OPP_ABM_CONTROL`: ABM backlight PWM source selection.
- `DSCRM0_DSCRM_DSC_FORWARD_CONFIG` through `DSCRM3_DSCRM_DSC_FORWARD_CONFIG`: DSC forward enable, OPP pipe source selection, double-buffer update pending, and forward-enable status for four DSC remapper instances.

These macros describe global/shared OPP routing and clock state rather than per-pixel formatting registers.

### DC_PERFMON14

Lines 20690-20815 define a complete `DC_PERFMON14` performance monitor macro family:

- `DC_PERFMON14_PERFCOUNTER_CNTL`: event select, counter value select, increment mode, hardware control select, run-enable mode, count-off start disable, restart, interrupt enable, off mask, active state, selected counter, and high threshold.
- `DC_PERFMON14_PERFCOUNTER_CNTL2`: counted value type, hardware start/stop selectors, count-off selector, secondary select, and high-threshold second field.
- `DC_PERFMON14_PERFCOUNTER_STATE`: current state and state selectors for counters 0-7.
- `DC_PERFMON14_PERFMON_CNTL` and `PERFMON_CNTL2`: monitor state, report count, count-off boolean/interrupt handling, clock enable, and run-enable start/stop selectors.
- `DC_PERFMON14_PERFMON_CVALUE_INT_MISC`, `CVALUE_LOW`, `HI`, and `LOW`: per-counter interrupt status/ack bits, high/low current-value windows, and read selector.

These fields expose both programming state and readback/interrupt state for display performance counting.

### ODM/OPTC input instances 0-3

Lines 20816-21015 define four repeated ODM input/OPTC input groups:

- `ODM*_OPTC_INPUT_GLOBAL_CONTROL`: soft reset, underflow interrupt enable/type/status/clear, current underflow status, and double-buffer pending.
- `ODM*_OPTC_DATA_SOURCE_SELECT`: input/output segment counts and source selectors for segments 0-3.
- `ODM*_OPTC_DATA_FORMAT_CONTROL`: data format and DSC mode.
- `ODM*_OPTC_BYTES_PER_PIXEL`: DSC bytes-per-pixel field.
- `ODM*_OPTC_WIDTH_CONTROL`: segment width and DSC slice width.
- `ODM*_OPTC_INPUT_CLOCK_CONTROL`: input clock gate disable, enable, and clock-on status.
- `ODM*_OPTC_MEMORY_CONFIG`: memory select and memory-select status.
- `ODM*_OPTC_INPUT_SPARE_REGISTER`: full-width spare register field.

These macros are used by ODM combine/split paths, DSC forwarding, and timing generator input routing.

### OTG0 timing generator

Lines 21016-21700 define a broad OTG0 timing-generator family:

- Horizontal and vertical timing: total, blank start/end, sync start/end/control, vertical total min/max/mid, and vertical total control/status.
- Trigger and force controls: TRIGA/TRIGB setup, manual triggers, force-count-now, stereo force next eye, manual force vsync next line, and trigger manual control.
- Core OTG state: OTG control, interlace control/status, pixel data readback, status, current position, frame counters, count control/reset, vertical sync control, snapshot status/control/position/frame.
- Interrupts and double-buffering: interrupt masks/types for vsync/triggers/global-sync events, update lock, double-buffer update pending bits, update instantly, and DRR timing buffer update mode.
- Vertical interrupts: interrupt 0/1/2 positions, enables, statuses, clears, and types.
- CRC capture: CRC control, capture-window coordinates for CRC0/CRC1 window A/B, CRC0-CRC3 data readbacks, and CRC signature masks.
- Static-screen and 3D structure: static-screen event/frame/CPU interrupt/status/override fields; 3D structure enable, update mode, stereo select override, frame-count reset/pending/count.
- Global synchronization: GSL vsync gap, master update mode/lock, clock control, vstartup/vupdate/vready params, global sync status flags, GSL control/window, vupdate keepout, global controls 0-4, and DRR timing interrupt/status/change/window/control fields.
- Miscellaneous request/DSC/update state: M constant DTO fields, request control, DSC start position, pipe update status, and spare register.

This is the densest control-plane section in the chunk. Many OTG0 fields are status, pending, interrupt, or timing latch bits that consumers must sequence around vertical update windows.

### OTG1 beginning

Lines 21702-22136 begin the same timing-generator macro family for OTG1. The visible portion covers:

- Horizontal and vertical timing totals, blanks, syncs, min/max/mid, vertical total control/status, and nominal-vsync status.
- TRIGA/TRIGB trigger controls and manual trigger fields.
- Force-count, stereo, interlace, pixel readback, status, position, frame/vf/hv counts, count control/reset, and vertical sync control.
- Stereo status/control and snapshot status/control/position/frame.
- Interrupt control, update lock, double-buffer update state, master enable, and vertical interrupt 0/1/2 controls.
- CRC control, CRC0/CRC1 capture windows, CRC0-CRC3 data readbacks, and only the first shift definition for `OTG1_OTG_CRC_SIG_RED_GREEN_MASK`.

The rest of OTG1 CRC signature masks and later OTG1 static-screen/global-sync/DRR controls are outside this chunk.

## Control Flow And State

There is no runtime control flow in this header. The implied control flow is in downstream register users:

1. Choose a generated register address from the companion offset/header files.
2. Use these `*_MASK` and `*__SHIFT` macros to pack or extract individual fields.
3. Read/modify/write MMIO registers through AMDGPU display register helpers.
4. Poll or handle status, pending, and interrupt fields where required by hardware sequencing.

The state represented here includes formatter dither/clamp/subsampling state, display pattern generator state, OPP buffer and pipe clock state, OPP CRC state, DSC forwarding routes, performance-monitor counters and interrupts, ODM input routing/underflow/clock state, and OTG0/OTG1 timing, trigger, update, interrupt, CRC, static-screen, global-sync, and DRR state.

## Dependencies

- This file supplies only shift and mask constants. Correct register addresses, base indices, and instance lists must come from the companion DCN 3.5.0 ASIC register offset headers and display block register tables.
- Consumers are AMDGPU DC display code paths that combine these macros with register access helpers such as generated `REG_FIELD`, `REG_SET`, `REG_GET`, or equivalent AMD display macros.
- The macro names are ASIC- and instance-specific. Reusing these masks with another DCN version or a mismatched instance register can silently set the wrong bits.
- Several repeated instance groups depend on external code selecting consistent FMT/DPG/OPPBUF/OPP_PIPE/OPP_PIPE_CRC, ODM, DSCRM, and OTG instances.

## Risks

- Generated-header drift is high impact: a wrong shift or mask can corrupt adjacent packed fields in hardware registers.
- This chunk has partial boundary registers. `FMT0_FMT_BIT_DEPTH_CONTROL` is incomplete at the start, and `OTG1_OTG_CRC_SIG_RED_GREEN_MASK` is incomplete at the end; cross-chunk merging is required for full register coverage.
- Packed-register updates require read/modify/write discipline unless a full-register overwrite is intentional.
- Status, clear, ack, pending, and interrupt fields share registers with enables and configuration fields in several families; careless writes can lose events or clear state unexpectedly.
- Timing-generator and double-buffer fields are sequencing-sensitive. Updating OTG timing, trigger, DRR, or global-sync fields without respecting pending/update-lock semantics can cause display glitches.
- Indexed or readback-style fields, especially CRC and perfmon read selectors, require consumers to follow the hardware access sequence defined outside this header.

## Unresolved Cross-Chunk References

- Previous chunk: full `FMT0_FMT_CONTROL` and the first `FMT0_FMT_BIT_DEPTH_CONTROL` shift/mask definitions.
- Next chunk: completion of `OTG1_OTG_CRC_SIG_RED_GREEN_MASK`, `OTG1_OTG_CRC_SIG_BLUE_CONTROL_MASK`, and later OTG1 static-screen/3D/global-sync/DRR/request/update fields.
- Companion files: DCN 3.5.0 register address definitions and AMD display block register tables are needed to map these field masks to actual MMIO addresses.
