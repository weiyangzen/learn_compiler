# Chunk Research: chunk_b7054b0341a3_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h`
Line range: 24908-27458

## Scope

This chunk is a generated AMD DCN 3.0.2 register shift/mask header slice. It contains C preprocessor constants only: no functions, structs, runtime branches, or direct MMIO access. The constants define bit positions (`__SHIFT`) and masks (`_MASK`) for display controller fields in OPP, ODM/OPTC input, and OTG timing-generator address blocks.

The range starts mid-register in `FMT1_FMT_CLAMP_COMPONENT_G`, covers the remaining OPP1 fields plus complete repeated OPP2-OPP4 groups, OPP top/DSC/perfmon support, ODM0-ODM4 input groups, the full visible `OTG0` timing/control bank, and ends mid-register inside `OTG1_OTG_STEREO_STATUS`. Within the requested range there are 2,129 `#define` entries: 1,067 shift macros and 1,062 mask macros. The count is intentionally imbalanced because the chunk begins and ends in the middle of generated register-field pairs.

## APIs And Macro Surface

The exported API is the generated macro namespace:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Visible families include:

- `FMT1_*` tail fields and complete `FMT2_*` through `FMT4_*` formatter fields for clamp bounds, dynamic expansion, pixel encoding/subsampling, double-buffer pending status, bit-depth truncation, spatial/temporal dithering, FRC selection, random dither seeds, color offsets, clamp control, side-by-side stereo active width, 4:2:0 memory power state, and 4:2:2 edge pixel count.
- `DPG1_*` through `DPG4_*` display pattern generator fields for enable, mode, dynamic range, bit depth, vertical/horizontal resolution, field polarity, ramp offsets/increments, active dimensions, two-color component values, segment offsets, and double-buffer pending status.
- `OPPBUF1_*` through `OPPBUF4_*` output-pipe buffer fields for active width, display segmentation, overlap pixels, pixel repetition, double-buffer pending status, 3D vertical active spacing, dummy RGB data, and padded segment pixels.
- `OPP_PIPE1_*` through `OPP_PIPE4_*` clock and bypass fields: pipe clock enable, clock-on status, and digital bypass enable.
- `OPP_PIPE_CRC1_*` through `OPP_PIPE_CRC4_*` OPP pipe CRC controls, masks, and results for enable/continuous modes, stereo/interlace modes, pixel/source selection, one-shot pending status, and A/R/G/B/C result words.
- `OPP_TOP_CLK_CONTROL` and `OPP_ABM_CONTROL`, exposing top-level OPP clock gating/enable/on fields and an ABM output mux selection.
- `DSCRM0_*` through `DSCRM4_*`, defining DSC forward configuration fields such as enable, source select, slice width, DSC bytes per pixel, and slice height.
- `DC_PERFMON16_*`, an OPP-side performance monitor bank with counter control, event selection, counter state, count-off interrupt controls, counter high/low readback, current-value interrupt status/clear, and run-enable source selection.
- `ODM0_*` through `ODM4_*` OPTC/ODM input fields for soft reset, underflow interrupt/status/clear, data source and segment selection, data format, DSC mode, bytes per pixel, segment/slice width, input clock enable/on, memory selection, and spare registers.
- `OTG0_*`, a large timing-generator block covering horizontal/vertical totals, blanking and sync windows, dynamic refresh-rate vertical-total controls, VTotal/vsync interrupt status, trigger A/B controls, force-count-now, flow control, stereo/interlace state, pixel readback, counters, snapshots, interrupts, double-buffering, master enable, blank color, CRC windows/data/masks, static screen detection, 3D structure control, global sync lock, update-lock/GSL controls, DRR controls, DTO constants, request control, DSC start position, pipe update status, and spare register fields.
- The beginning of `OTG1_*`, covering its basic horizontal/vertical timing, trigger, force-count, flow, master/interlace/status/counter, vertical sync, and partial stereo-status fields.

Most fields are packed into 32-bit register words with recurring layouts: low/high 16-bit value pairs, 13- to 15-bit timing coordinates, single-bit control/status/clear fields, small enum selectors, and high-bit enable or pending flags.

## Control Flow

There is no executable control flow in this header chunk. Runtime behavior is supplied by downstream AMDGPU display/DC code that includes this file and combines these constants with matching register offsets.

The implied consumer flow is:

1. Select the MMIO register address from the corresponding DCN 3.0.2 offset/register-list header.
2. Use the `__SHIFT` macro to position a field value and the `_MASK` macro to isolate or preserve the target field.
3. Write or read the hardware register through AMD display register helper macros.
4. For status, interrupt, CRC, counter, and readback registers, extract fields with the same masks and shifts.

The chunk itself is ordered by generated hardware address blocks, not by C dependency. Repeated per-pipe blocks (`FMTn`, `DPGn`, `OPPBUFn`, `OPP_PIPE n`, `OPP_PIPE_CRCn`, `ODMn`, and `OTGn`) share field layouts with only the instance number changed.

## State Model

No C storage is declared here, but the macros describe hardware state:

- Formatter state: clamp ranges, color format, dynamic expansion, pixel/subsampling mode, dither/truncate/FRC configuration, random seeds, offsets, low-power 4:2:0 memory state, and double-buffer update pending bits.
- Pattern generator state: test-pattern enable/mode, ramp parameters, active dimensions, colors, output segment location, and pending double-buffer updates.
- OPP buffer/pipe state: segmentation, repetition, 3D dummy data, pipe clock enable/on state, digital bypass, and pipe-level CRC configuration/result state.
- DSC routing state: per-DSCRM forwarding enable, source selection, slice geometry, and compressed stream byte-rate fields.
- Perfmon state: selected events, counted-value selectors, state for counters 0-7, count-off interrupt status/clear controls, high/low counter values, and run-enable gating.
- ODM input state: soft resets, underflow status and interrupt handling, selected OPP/segment sources, data/DSC format, bytes per pixel, slice/segment widths, clock state, and memory selection.
- OTG state: timing totals and windows, sync polarity/mode, dynamic refresh-rate VTotal changes, interrupt/event status and clear bits, trigger inputs, master enable, interlace/stereo status, CRC capture windows/data, snapshot/readback counters, update locking, global sync lock, flow control, and static-screen/3D/DSC positioning state.

Several field names imply hardware access semantics that are not encoded by the mask values alone, including `*_CLEAR`, `*_ACK`, `*_INT_STATUS`, `*_EVENT_OCCURRED`, `*_PENDING`, `*_LOCK`, `*_READBACK_DB_REG_VALUE_EN`, and clock `*_ON` fields.

## Dependencies

This chunk depends on the rest of `dcn_3_0_2_sh_mask.h` for a complete generated macro namespace. It also depends on the paired DCN 3.0.2 register offset/header files, because masks and shifts are only meaningful when used with the correct register addresses.

Downstream consumers are AMDGPU display/DC register programming paths under `drivers/gpu/drm/amd/display` and related generated register helper tables. These users typically depend on exact macro spellings through helper macros that assemble register, mask, and shift names at compile time.

The hardware dependency is the DCN 3.0.2 ASIC register layout. This file is generated hardware-interface data; the legal enum values, reset values, access types, and sequencing constraints must come from hardware documentation or higher-level driver code.

## Risks

- A wrong shift or mask can silently program the wrong hardware field, affecting display timing, color formatting, dithering, DSC routing, OPP clocks, CRC capture, underflow handling, interrupts, global sync lock, or dynamic refresh behavior.
- Repeated instance blocks are vulnerable to prefix drift. An incorrect `FMT3`, `OPP_PIPE_CRC4`, `ODM2`, or `OTG1` prefix would compile but bind a field to the wrong generated namespace.
- The chunk boundaries split registers. Lines 24908-24909 are only the mask half of `FMT1_FMT_CLAMP_COMPONENT_G`, while lines 27452-27458 provide only the shift half of `OTG1_OTG_STEREO_STATUS`; completeness must be checked against adjacent chunks.
- Field names ending in status, pending, clear, or ack imply side effects or read-only/write-one-to-clear behavior, but this header does not express those access rules. Consumers must preserve sequencing in the higher-level register programming code.
- High-bit masks such as `0x80000000L` and full-width-style masks rely on downstream code using the expected register-width types. Treating these as signed arithmetic values would be unsafe outside normal kernel register-helper conventions.
- Generated macro names are part of the build API. Renaming, deduplicating, or normalizing apparent repetitions would break generated `SF`/register-list style consumers.

## Unresolved Cross-Chunk References

- The previous chunk owns the start of the `FMT1_FMT_CLAMP_COMPONENT_G` register and earlier `FMT1_FMT_CLAMP_COMPONENT_R` definitions.
- `FMT0`, `DPG0`, `OPPBUF0`, `OPP_PIPE0`, and `OPP_PIPE_CRC0` are outside this range; this slice starts after those OPP0 definitions.
- The chunk covers OPP/formatter instances only through `4`; any `5` or later instances, if present for this ASIC header, are outside this slice.
- Register offsets, enum meanings, reset values, and access permissions are not present here and must be resolved from paired generated offset/enum headers or display driver code.
- `OTG1_OTG_STEREO_STATUS` is incomplete in this chunk: masks for the visible shift fields and subsequent `OTG1` stereo/snapshot/interrupt/update/CRC/global-control definitions continue after line 27458.
- Higher-level sequencing for update locks, GSL, DRR, CRC one-shot capture, interrupt clearing, and double-buffer programming is outside this header and must be researched in AMD display/DC consumers.
