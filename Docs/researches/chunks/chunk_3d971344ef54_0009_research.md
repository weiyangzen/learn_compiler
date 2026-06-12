# Chunk Research: chunk_3d971344ef54_0009

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_sh_mask.h`
Line range: 20056-22612

## Scope

This chunk is part of a generated AMD DCN 1.0 ASIC register shift/mask header. It does not define C functions, structs, or runtime control flow. Its API surface is a large set of preprocessor constants named as:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Consumers use these macros with register read/modify/write helpers elsewhere in the DRM AMD display driver to pack and extract bitfields for DCN display hardware registers. The chunk contains 1062 shift/mask `#define` lines.

## Register API Groups

### ABM1 histogram result tail

Lines 20056-20129 finish the `ABM1_DC_ABM1_*` register block:

- `ABM1_DC_ABM1_HG_RESULT_1` through `ABM1_DC_ABM1_HG_RESULT_24` each expose one 32-bit field at shift 0 with mask `0xFFFFFFFFL`.
- `ABM1_DC_ABM1_BL_MASTER_LOCK` exposes a single lock bit at bit 31 with mask `0x80000000L`.

This is a cross-chunk continuation from earlier ABM1 histogram-bin definitions. The chunk starts immediately after the `ABM1_DC_ABM1_HG_RESULT_1` comment on line 20055, so the register comment for the first result belongs to the previous chunk.

### OPP formatter instances 0-5

Lines 20132-21129 define six near-identical OPP formatter (`FMT0` through `FMT5`) register groups. Each instance includes masks and shifts for:

- Component clamp lower/upper bounds for R/G/B.
- Dynamic expansion enable and mode.
- Main formatter control fields: stereosync override, spatial dither frame counter, pixel encoding, subsampling mode/order, CB/CR bit-reduction bypass, and double-buffer update pending.
- Bit-depth control fields for truncation, spatial dithering, frame/RGB/high-pass randomization, temporal dithering, temporal reset, and FRC selectors.
- Dither random seeds and per-channel offsets.
- Clamp enable/color format.
- Side-by-side stereo active width.
- `FMT_MAP420_MEMORY_CONTROL` memory power force/disable/state fields for 4:2:0 mapping memory.

The field layout is repeated with the instance prefix changed only by the numeric suffix. This repetition is important: higher-level code can use per-instance register tables while relying on equivalent bit layouts across pipes.

### OPP buffer, pipe, and pipe CRC instances 0-5

Lines 20237-21204 define repeated OPP output buffer and pipe-control blocks for instances 0-5:

- `OPPBUF*_OPPBUF_CONTROL` exposes active width, display segmentation, overlap pixels, pixel repetition, and a double-buffer pending bit.
- `OPPBUF*_OPPBUF_3D_PARAMETERS_0/1` exposes 3D active-space sizes and dummy RGB data.
- `OPP_PIPE*_OPP_PIPE_CONTROL` exposes pipe clock enable/on status and digital bypass.
- `OPP_PIPE_CRC*_OPP_PIPE_CRC_CONTROL` exposes CRC enable, continuous enable, stereo/interlace modes and enables, pixel/source select, and one-shot pending.
- CRC mask and result registers expose 16-bit CRC components split across result words.

The OPP pipe CRC blocks use `OPP_PIPE_CRC0` through `OPP_PIPE_CRC5` prefixes rather than embedding the pipe number after `OPP_PIPE`. This naming must match generated register address macros in adjacent headers.

### OPP top and perfmon

Lines 21206-21355 define shared OPP top/performance-monitor fields:

- `OPP_TOP_CLK_CONTROL` gates OPP clocks, selects a test clock, and reports `OPP_ABM0_CLOCK_ON` / `OPP_ABM1_CLOCK_ON`.
- `DC_PERFMON17_*` defines performance counter control, counter state selectors for counters 0-7, perfmon state, run/stop trigger selectors, interrupt status/ack bits, and high/low counter-value readout fields.

These macros depend on the larger perfmon framework elsewhere in the file and driver. The `17` instance number implies this block is one of many generated DC perfmon instances, so consumers must use matching address definitions from the companion register header.

### ODM input instances 0-5

Lines 21358-21529 define `ODM0` through `ODM5` OPTC input blocks:

- `OPTC_INPUT_GLOBAL_CONTROL` includes soft reset, underflow interrupt enable/type/status, occurred status, and clear bit.
- `OPTC_DATA_SOURCE_SELECT` exposes `OPTC_SRC_SEL`.
- `OPTC_INPUT_CLOCK_CONTROL` exposes clock gate disable, clock enable, and clock-on status.
- `OPTC_INPUT_SPARE_REGISTER` is a full 32-bit spare field.

The six instances share identical bit layouts. Driver code that maps ODM pipes to display controllers can use these masks consistently across instances.

### OTG0 timing generator

Lines 21532-22344 define the complete visible `OTG0` timing-generator mask block. It includes:

- Basic horizontal and vertical timing: totals, blank start/end, sync start/end, sync polarity, and timing-control fields.
- Dynamic vertical-total control: min/max/mid totals, min/max selection, frame timing, vertical-count init, mode, double-buffer enable, and double-buffer pending.
- V-total and vsync nominal interrupt status/clear fields.
- Trigger A/B controls, manual triggers, force-count-now control, flow control, stereo force-next-eye, and AV sync counter.
- Master enable/control, blanking control, pipe abort, interlace control/status, field indication, pixel data readback, scanout status, position, frame count, VF count, HV count, counter control/reset, and manual vsync forcing.
- Stereo status/control, snapshot status/control/position/frame, interrupt control, update lock, double-buffer control, test pattern control/parameters/color, blank/black color registers, vertical interrupt positions and controls, CRC control/windows/results/masks, static screen control, 3D structure control, GSL and global-sync controls/status, master update lock/mode, clock control, vstartup/vupdate/vready parameters, global control registers, manual trigger/flow control, range timing interrupt status, DRR control, request control, and spare register.

This is the densest state surface in the chunk. Although the header has no logic, these masks describe timing-generator state machines that other code drives carefully around vertical blank, double-buffer updates, interrupts, CRC capture, stereo/3D mode, and global sync lock.

### OTG1 timing generator start

Lines 22346-22612 begin the corresponding `OTG1` timing-generator block. The visible portion covers:

- Horizontal/vertical timing totals and sync controls.
- V-total min/max/mid and v-total control.
- V-total and vsync nominal interrupt status.
- V blank and V sync A fields.
- Trigger A/B controls and manual trigger bits.
- Force-count-now control, flow control, stereo force-next-eye, AV sync counter.
- Master enable/control, blank control, pipe abort, interlace control/status, field indication, pixel data readback, live timing status, position/count readbacks, counter control/reset, manual vsync forcing, and the start of vertical sync control.

The line range ends before the complete `OTG1_OTG_VERT_SYNC_CONTROL` definition. The shift for `OTG_AUTO_FORCE_VSYNC_MODE` is present at line 22610, and masks for occurred/clear are present at lines 22611-22612, but the matching `OTG_AUTO_FORCE_VSYNC_MODE_MASK` is outside this chunk on line 22613.

## Control Flow and State

There is no executable control flow in this chunk. The effective control flow is imposed by downstream register programming sequences that include this header:

- Shift macros define where values are packed into 32-bit MMIO registers.
- Mask macros define what bits are updated or extracted.
- Pending/status/clear fields imply write-one-to-clear or status polling patterns in driver code, but those semantics are not implemented here.
- Double-buffer, update-lock, vblank, CRC one-shot, trigger, underflow, and interrupt fields represent hardware state transitions controlled by other DCN modules.

Important hardware state surfaces visible in this chunk include:

- ABM histogram readout and backlight master lock.
- OPP formatter color conversion, dithering, clamping, stereo, memory power, and CRC state.
- OPP and ODM clock/reset/underflow state.
- DC perfmon counter configuration, active state, interrupt status/ack, and readout state.
- OTG scan timing, interrupts, CRC windows/results, stereo/3D, global sync, DRR, update locks, and test-pattern state.

## Dependencies

This header depends on external generated register address headers for the actual MMIO register offsets. The macros here are only field encodings.

Expected consumers include AMD display driver code that uses generated macros through register helper layers such as `REG_SET`, `REG_UPDATE`, `REG_GET`, or equivalent DCN register-access helpers. Those helpers usually combine a register address macro with the shift/mask names from this file.

The chunk also depends on consistent naming with adjacent generated headers:

- Register address definitions must use matching prefixes such as `FMT0_`, `OPPBUF0_`, `OPP_PIPE_CRC0_`, `ODM0_`, `OTG0_`, and `OTG1_`.
- Earlier chunks define preceding ABM1 histogram fields and likely other HUBP/CNVC/OPP instances.
- Later chunks continue `OTG1` and likely define additional OTG instances and downstream OPTC fields.

## Risks

- Manual edits are high risk. This is generated hardware register data, and a one-bit shift or mask error can corrupt display timing, CRC capture, interrupt handling, clock gating, color formatting, or power state programming.
- The repeated instance layout invites copy/paste drift. `FMT0`-`FMT5`, `OPPBUF0`-`OPPBUF5`, `OPP_PIPE_CRC0`-`OPP_PIPE_CRC5`, and `ODM0`-`ODM5` should remain layout-identical unless the hardware spec explicitly differs.
- Status and clear bits share nearby names. Fields such as `*_STATUS`, `*_INT_STATUS`, `*_CLEAR`, `*_ACK`, and `*_PENDING` must not be interchanged by consumers.
- Some full-register masks use `0xFFFFFFFFL`; code must preserve unsigned 32-bit behavior when these constants are used in expressions on different host ABIs.
- The chunk boundary splits a register definition at `OTG1_OTG_VERT_SYNC_CONTROL`, so any generated validation that operates per chunk must account for macros completed in the next chunk.
- The header names include hardware spelling as generated, including unusual forms like `OPP_PIPE_CRC*_...`; changing names for style would break consumers.

## Unresolved Cross-Chunk References

- The first visible macro, `ABM1_DC_ABM1_HG_RESULT_1__...`, belongs to a register comment on line 20055, just before this chunk. Earlier ABM1 histogram bin and configuration context is outside this range.
- `OTG1_OTG_VERT_SYNC_CONTROL__OTG_AUTO_FORCE_VSYNC_MODE_MASK` is immediately after the chunk on line 22613. This chunk has the shift but not the corresponding mask.
- `OTG1_OTG_STEREO_STATUS` and the rest of the `OTG1` register block begin after line 22613 and must be covered by the next chunk.
- The companion register address macros and the driver code that reads/writes these masks are outside this file chunk, so exact call sites and sequencing rules must be resolved from other source files.
