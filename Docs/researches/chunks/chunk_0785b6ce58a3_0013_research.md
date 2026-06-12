# Chunk Research: chunk_0785b6ce58a3_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h`  
Line range: 29976-32486

## Scope

This chunk is a generated DCN 2.0.0 ASIC register field header slice. It exports C preprocessor constants only: `__SHIFT` bit offsets and `_MASK` bit masks for display-engine MMIO register fields. There are no functions, structs, calls, branches, loops, locks, or direct register accesses in the slice. The usable API surface is the macro namespace consumed by AMDGPU/DC register helpers together with companion register-offset headers.

The range starts in the middle of the `FMT5_FMT_CONTROL` field list and ends after the early `OTG2_OTG_VSYNC_NOM_INT_STATUS` fields. It fully covers complete per-instance blocks for late formatter/OPP pipe 5 definitions, OPP top/DSC/perfmon definitions, ODM instances 0-5, complete OTG timing-generator instances 0-1, and the first timing fields of OTG instance 2.

## Exported APIs and Macro Families

- `FMT5_*` tail macros expose formatter instance 5 fields for pixel encoding, subsampling, CbCr bit reduction bypass, double-buffer pending status, PTI enable, bit-depth/truncation/spatial and temporal dither controls, random dither seeds and offsets, clamp control, side-by-side stereo active width, 4:2:0 memory power control, and 4:2:2 left-edge extra pixel count.
- `DPG5_*` macros describe display pattern generator instance 5: enable/mode, dynamic range, bit depth, resolution selector fields, field polarity, ramp increments and offsets, active dimensions, RGB/YCbCr color pairs, segment offset/width, and double-buffer pending status.
- `OPPBUF5_*`, `OPP_PIPE5_*`, and `OPP_PIPE_CRC5_*` cover output pixel processor pipe 5 buffering, 3D dummy data and padding, pipe clock/digital bypass controls, pipe CRC enable/mode/source/pixel selection, mask selection, and CRC result readback fields.
- `OPP_TOP_CLK_CONTROL` exposes top-level OPP display clock gate disables, ABM clock gate/status fields, and test clock selection.
- `DSCRM0_*` through `DSCRM5_*` each expose the same DSC forward configuration fields: forward enable, OPP pipe source select, double-buffer update pending, and enable status.
- `DC_PERFMON18_*` macros define one display performance monitor block: counter event/value selection, increment/run/interrupt modes, active state, counter state selectors for counters 0-7, global perfmon state/report count/count-off interrupt status and ack, clock enable, run-enable start/stop selectors, per-counter interrupt status/ack, and high/low counter-value readback fields.
- `ODM0_*` through `ODM5_*` cover OPTC input/ODM instance controls: input soft reset and enable state, memory power force/disable/status/default state, segmented/two-pixel/stereo format controls, data-source and DSC source selects, memory selector, H/V 3D structure selection, 4:2:0 enable, bytes per pixel, active width, input clock enable/on status, memory config, and spare register fields.
- `OTG0_*` and `OTG1_*` are complete timing-generator macro sets in this chunk. They cover horizontal/vertical totals, blanking, sync timing and polarity, dynamic refresh rate total min/max/mid control, v-total and vsync interrupt status, trigger A/B routing and manual trigger, force-count-now, flow control, stereo and AV sync controls, master enable, blanking, pipe abort, interlace, readback/status counters, snapshot controls, interrupt controls, update locks and double buffering, blank/black colors and extended color bits, vertical interrupt 0-2 controls, CRC control/window/data/masks, static-screen detection, 3D structure, global swap lock/status, master update mode/locks, clock control, startup/update/ready parameters, global control registers, manual flow/trigger controls, range timing update status, DRR status, DSC start position, pipe update status, and spare register fields.
- `OTG2_*` begins the next timing-generator instance. This chunk includes only the early timing fields through nominal vsync interrupt status: H total/blank/sync controls, H timing divide-by-2 control, V total/min/max/mid, V total dynamic control, V total interrupt status, and nominal vsync interrupt clear/status fields.

## Control Flow and Programming Model

This header has no executable control flow. The field names expose the programming model that driver code elsewhere follows:

- Formatter and OPP programming is staged around double-buffered fields and pending status bits such as `FMT5_FMT_CONTROL__FMT_DOUBLE_BUFFER_REG_UPDATE_PENDING`, `DPG5_DPG_STATUS__DPG_DOUBLE_BUFFER_PENDING`, `OPPBUF5_OPPBUF_CONTROL__OPPBUF_DOUBLE_BUFFER_PENDING`, and `DSCRM*_DSCRM_DSC_FORWARD_CONFIG__DSCRM_DSC_DOUBLE_BUFFER_REG_UPDATE_PENDING`.
- CRC and performance monitoring use enable/select/readback flows: configure source/mode/masks, enable or arm capture/counting, poll or service interrupt/status fields, then read result or value registers. This appears in `OPP_PIPE_CRC5_*`, `OTG*_OTG_CRC_*`, and `DC_PERFMON18_*`.
- ODM fields imply a source-routing setup flow from OPP/DSC inputs into OPTC timing: select data source, data format, width, bytes per pixel, memory/clock state, then enable or observe input state.
- OTG fields imply the normal timing-generator sequence: program totals, blanking, syncs, trigger/flow/stereo/interlace options, color fallback values, CRC windows, update-lock behavior, and interrupt positions before or while enabling the timing generator.
- Interrupt-style registers follow common status/clear/mask/type conventions. Examples include v-total events, nominal vsync clear, vertical interrupt controls, global sync events, range timing update, pipe update clears, and perf counter status/ack fields.

## State Represented

The macros represent bit layouts for hardware state, not software-owned variables. Visible state categories include:

- Formatter state for FMT5 pixel encoding, chroma subsampling, bit reduction, truncation, spatial/temporal dithering, dither seeds, clamp configuration, stereo width, 4:2:0 memory power, and 4:2:2 edge handling.
- Test-pattern and output-pipe state for DPG5 colors/dimensions/ramp/segmenting, OPPBUF5 active width/segmentation/pixel repetition/3D padding, OPP pipe 5 clock/bypass state, and pipe CRC results.
- DSC routing state for six DSCRM instances, including the selected OPP pipe source and whether DSC forwarding is enabled or pending update.
- Perfmon state for selected events, per-counter control/state, count-off interrupt state, value high/low readback, run gating, and clock enable.
- ODM input state for six OPTC input blocks, including memory power status, reset, source selection, DSC source, stereo/4:2:0 format handling, active width, input clock status, and spare state.
- OTG0/OTG1 timing state including full scan timing, trigger routing, flow-control input status, stereo/field/interlace status, master enable status, current scan position, frame and vertical-field counters, snapshot state, interrupt positions, CRC data, static-screen detection, global swap-lock synchronization, update locks, DRR last-used total, DSC start position, and flip/DC/cursor update pending/taken status.
- OTG2 timing state is only partially visible and currently limited to early horizontal/vertical timing and nominal vsync/v-total interrupt state.

## Dependencies and Consumers

This slice depends only on C preprocessor inclusion and the generated AMD ASIC register-header naming convention. It is intended to be used with companion DCN 2.0.0 offset/base-index headers, especially the matching register address definitions for `FMT5`, `DPG5`, `OPPBUF5`, `OPP_PIPE5`, `OPP_PIPE_CRC5`, `DSCRM*`, `DC_PERFMON18`, `ODM*`, and `OTG*`.

The actual consumers are AMDGPU Display Core register-access helpers and block-specific driver code that combine an MMIO offset, field mask, and field shift to read, compose, update, or poll hardware fields. Enumeration values for multi-bit fields, register access ordering, clock/power-domain prerequisites, write-one-to-clear behavior, and hardware reset defaults are not defined in this chunk.

## Risks

- The chunk begins mid-register in `FMT5_FMT_CONTROL`; earlier shifts and the register comment are outside this range. Treating this report as a complete formatter-5 description would miss fields before line 29976.
- `OTG2` is only partially present. Code or documentation generated from this chunk alone would describe OTG2 as much smaller than OTG0/OTG1 even though following chunks likely continue the repeated timing-generator layout.
- Many macros encode status, clear, mask, and type bits in adjacent positions. Driver code must preserve unrelated bits and respect write-clear or ack semantics that are not documented here.
- Repeated instance families invite copy/paste or generated-database drift. `DSCRM0-5`, `ODM0-5`, and `OTG0-2` field layouts should remain intentionally aligned unless hardware documentation says otherwise.
- Incorrect masks or shifts in a generated hardware header can silently corrupt unrelated MMIO fields, causing display timing errors, CRC/perfmon misreads, routing failures, or hangs.
- Field widths alone do not document valid value ranges, units, or sequencing constraints. For timing totals, interrupt positions, DSC start positions, color depths, source selects, and power-state controls, the driver must rely on hardware specs and surrounding DC logic.

## Unresolved Cross-Chunk References

- Lines before 29976 contain the beginning of `FMT5_FMT_CONTROL` and preceding FMT5 register definitions, including the comment and first visible control fields.
- Earlier chunks likely define FMT5 clamp component registers, dynamic expansion control, and OPP pipe 4 or earlier OPP/FMT instances, which are needed to compare instance consistency.
- Later lines continue the `OTG2` block after `OTG2_OTG_VSYNC_NOM_INT_STATUS`, starting with additional vertical blank/sync, trigger, control, status, interrupt, CRC, update-lock, GSL, and pipe-update fields.
- Companion `dcn_2_0_0_offset.h` or equivalent generated address headers are required to bind these shift/mask macros to actual MMIO addresses.
- Driver source outside this header is required to resolve semantic questions such as exact enum meanings, legal timing ranges, latch/update sequencing, and interrupt clear behavior.
