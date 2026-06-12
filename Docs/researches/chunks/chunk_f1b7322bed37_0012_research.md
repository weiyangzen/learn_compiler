# Chunk Research: chunk_f1b7322bed37_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`  
Line range: 27366-29920

## Scope

This chunk is a generated AMD DCN 3.0.0 register shift/mask header slice. It contains only preprocessor `#define` constants plus generated register/address-block comments; there are no C functions, structs, enums, executable statements, or conditional compilation directives in this range.

The slice starts inside the `CM5_CM_SHAPER_RAMA_END_CNTL_R` register definition, continues through CM5 shaper RAM/LUT fields, DPP5/OPP performance monitor blocks, six repeated OPP formatter/display-pattern/OPP-buffer/CRC instances, OPP top and DSC remap forwarding blocks, then ODM0-ODM5 OPTC input blocks. It ends at `ODM5_OPTC_MEMORY_CONFIG`, before the `ODM5_OPTC_INPUT_SPARE_REGISTER` definitions and before the next OTG0 address block.

The requested range contains 2,124 macro definitions: 1,062 `__SHIFT` constants and 1,062 `_MASK` constants.

## APIs And Exports

The public API surface is global C preprocessor symbols describing hardware register bit positions and masks. The generated naming convention is:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

These macros have no type checking, linkage, storage, or namespace isolation beyond preprocessor naming. They are intended to be consumed with the paired DCN 3.0.0 register address header and AMD display register-access helpers that pack and unpack MMIO fields.

Major exported macro families in this chunk are:

- `CM5_CM_SHAPER_RAMA_*`, `CM5_CM_SHAPER_RAMB_*`, `CM5_CM_MEM_PWR_*`, `CM5_CM_3DLUT_*`, and `CM5_CM_TEST_DEBUG_*`.
- `DC_PERFMON17_*` for DPP5 performance monitoring and `DC_PERFMON18_*` for OPP performance monitoring.
- `FMT0_*` through `FMT5_*`, `DPG0_*` through `DPG5_*`, `OPPBUF0_*` through `OPPBUF5_*`, `OPP_PIPE0_*` through `OPP_PIPE5_*`, and `OPP_PIPE_CRC0_*` through `OPP_PIPE_CRC5_*`.
- `OPP_TOP_CLK_CONTROL` and `OPP_ABM_CONTROL`.
- `DSCRM0_DSCRM_DSC_FORWARD_CONFIG` through `DSCRM5_DSCRM_DSC_FORWARD_CONFIG`.
- `ODM0_OPTC_*` through the in-range part of `ODM5_OPTC_*`.

## Register Groups

The CM5 color-management section covers:

- The tail of `CM5_CM_SHAPER_RAMA_END_CNTL_R`, defining red-channel end and end-base fields for shaper RAM A.
- `CM5_CM_SHAPER_RAMA_REGION_0_1` through `CM5_CM_SHAPER_RAMA_REGION_32_33`, each pairing two exponential-region LUT offsets with segment counts.
- `CM5_CM_SHAPER_RAMB_START_CNTL_*` and `CM5_CM_SHAPER_RAMB_END_CNTL_*` for blue, green, and red channel start/end metadata.
- `CM5_CM_SHAPER_RAMB_REGION_0_1` through `CM5_CM_SHAPER_RAMB_REGION_32_33`, mirroring the RAM A paired-region layout for shaper RAM B.
- `CM5_CM_MEM_PWR_CTRL2` and `CM5_CM_MEM_PWR_STATUS2`, covering shaper and HDR 3D LUT memory power force/disable/state fields.
- `CM5_CM_3DLUT_MODE`, index/data registers, 30-bit data access, read/write control, output normalization, per-channel output offset/scale, and CM test debug index/data fields.

`DC_PERFMON17` and `DC_PERFMON18` define the same performance-monitor register layout for different display blocks. The fields cover event selection, counted-value selection, increment/run/restart/interrupt controls, eight counter state slots, performance monitor state/repeat count, counter-off interrupt control/status/ack, run-enable start/stop selection, high/low counter value pieces, and per-counter interrupt status/ack bits.

Each OPP instance from 0 through 5 repeats a formatter, display pattern generator, OPP buffer, pipe control, and pipe CRC layout:

- `FMTn` registers define clamp lower/upper values for R/G/B, dynamic expansion enable/mode, pixel encoding/subsampling controls, double-buffer pending status, truncation and spatial/temporal dithering controls, random seeds and offsets, clamp color format, side-by-side stereo active width, 4:2:0 map memory power controls, and 4:2:2 edge-pixel control.
- `DPGn` registers define display pattern generator enable/mode/dynamic range/bit depth/resolution fields, ramp offsets/increments, active dimensions, two color values per component, segment offsets, and double-buffer pending status.
- `OPPBUFn` registers define active width, display segmentation, overlap pixels, pixel repetition, double-buffer pending status, 3D vertical active spacing, dummy data, and padded-pixel count.
- `OPP_PIPEn` registers define clock enable/status and digital bypass.
- `OPP_PIPE_CRCn` registers define CRC enable/continuous/stereo/interlace/pixel-source controls, one-shot pending status, CRC mask, and CRC result fields.

The OPP top section defines shared output-pixel-processor clock controls, ABM clock status bits for ABM0-ABM5, test clock selection, and ABM backlight PWM source selection.

The DSCRM0-DSCRM5 sections define DSC forward/remap configuration for each instance, including forward enable, OPP pipe source selection, double-buffer pending status, and forward-enable status.

The ODM0-ODM5 OPTC input sections define repeated output data merger input controls:

- Global input soft reset, underflow interrupt enable/type/status/clear/current, underflow occurred status, and double-buffer pending.
- Data source selection for input/output segment count and source selection for segments 0-3.
- Data format and DSC mode selection.
- DSC bytes-per-pixel, segment width, DSC slice width, input clock gate/enable/on status, memory selection, and spare register fields where included.
- ODM5 is incomplete in this chunk: it includes through `ODM5_OPTC_MEMORY_CONFIG` only.

## Control Flow

There is no local control flow in this header slice. Runtime behavior is supplied by driver code that uses these constants when reading or writing MMIO registers:

1. A consumer selects an MMIO register address from the companion address header.
2. The corresponding `__SHIFT` and `_MASK` macros identify the field within that register.
3. Register accessor helpers mask and shift values into writes, or mask and shift register reads back into field values.
4. Hardware state changes, status polling, interrupt acknowledgement, double-buffer synchronization, or counter sampling happen in the consuming driver logic.

The most visible downstream flows implied by the field names are color pipeline LUT programming, shaper region programming, formatter clamp/dither configuration, display pattern generation, OPP buffer setup, pipe clock/bypass control, CRC capture, DSC forwarding, ODM segment routing, OPTC input underflow handling, and display performance counter programming.

## State

This chunk stores no software state. It describes hardware-backed state in DCN MMIO registers.

Important state categories represented by the macros include:

- Color-management programming state: shaper RAM A/B exponential region boundaries, LUT offsets, segment counts, 3D LUT mode/size/current mode, LUT index/data ports, output normalization, and per-channel offset/scale.
- Power and clock state: CM shaper/HDR LUT memory power controls and status, FMT 4:2:0 memory low-power state, OPP top clock gating/status, OPP pipe clock enable/on, and ODM input clock gate/enable/on.
- Double-buffer and pending state: FMT, DPG, OPPBUF, DSCRM, and ODM fields expose pending status for hardware-latched updates.
- Interrupt/status state: performance counter interrupt status/ack bits and ODM underflow interrupt/status/clear/current bits.
- Pixel-processing configuration: clamp ranges, dynamic expansion, pixel encoding, subsampling, truncation, dithering, random seeds, stereo width, pattern dimensions/colors, buffer segmentation, and CRC control/results.
- Routing and merger state: DSC forward source selection, ODM input/output segment counts, segment source selection, data format, DSC mode, slice width, and memory selection.

## Dependencies

Direct dependencies are the companion DCN 3.0.0 register address definitions and the AMD display register accessor framework. This file by itself only provides bit layout; it does not identify MMIO offsets or perform accesses.

Likely consuming code is elsewhere under AMD display DCN/DCE modules, especially color-management, OPP, ODM/OPTC, CRC, performance monitor, and register-table code that builds field descriptors from these generated names. Hardware dependency is DCN 3.0.0 register-layout compatibility; these masks and shifts are not generally portable to other ASIC generations unless the generated headers intentionally match.

The chunk also depends on generator consistency across repeated instances. `FMT0`-`FMT5`, `DPG0`-`DPG5`, `OPPBUF0`-`OPPBUF5`, `OPP_PIPE0`-`OPP_PIPE5`, `OPP_PIPE_CRC0`-`OPP_PIPE_CRC5`, `DSCRM0`-`DSCRM5`, and `ODM0`-`ODM5` are intended to expose parallel field layouts with instance-specific prefixes.

## Risks

- **Generated-header correctness:** A wrong shift or mask silently corrupts MMIO bit operations and can cause incorrect color transforms, bad dithering/clamping, broken ODM routing, missed underflow handling, incorrect CRC results, or misleading performance counters.
- **Boundary incompleteness:** The line range begins after the `CM5_CM_SHAPER_RAMA_END_CNTL_R` comment and after RAMA B/G end-control fields, so the full shaper RAMA start/end sequence is split with the previous chunk. The line range also ends before `ODM5_OPTC_INPUT_SPARE_REGISTER`, so the ODM5 block is split with the next chunk.
- **Repeated-instance drift:** Most OPP and ODM blocks repeat layouts across six instances. A single divergent macro in one instance would be easy to overlook during manual review and could break only one pipe.
- **Status versus control ambiguity:** Macro names do not encode read-only, write-one-to-clear, sticky, self-clearing, or double-buffer semantics. Consumers must follow hardware documentation and existing driver sequencing for fields such as underflow clear, interrupt ack, pending bits, current status bits, and clock-on status.
- **Alias-like names:** Some field names contain `MASK` as part of the field name, such as `CM_3DLUT_WRITE_EN_MASK` and `PERFCOUNTER_OFF_MASK`; their exported mask macros therefore end in `_MASK_MASK`. Generic tooling must distinguish generated field names from the mask suffix.
- **Signed literal hazards:** Masks use `L` suffixes, including high-bit or full-width masks such as `0x80000000L`, `0xC0000000L`, `0xFFFF0000L`, and `0xFFFFFFFFL`. Consumers should use unsigned 32-bit register types and avoid signed-long assumptions.
- **Macro namespace collisions:** All exports are unscoped preprocessor names. Including multiple ASIC-generation shift/mask headers with overlapping names in one translation unit can create conflicts or accidental reuse if include boundaries are not controlled.

## Unresolved Cross-Chunk References

- The preceding chunk is needed for `CM5_CM_SHAPER_RAMA_START_CNTL_B/G/R`, `CM5_CM_SHAPER_RAMA_END_CNTL_B/G`, and the comment for `CM5_CM_SHAPER_RAMA_END_CNTL_R`.
- The following chunk is needed for `ODM5_OPTC_INPUT_SPARE_REGISTER`, the `dce_dc_optc_otg0_dispdec` address block, and the remaining OPTC timing definitions.
- The companion DCN 3.0.0 address header is required to map these field masks to actual MMIO offsets.
- The generated source database or script that produced this header is not visible in the chunk, so hardware access permissions, reset values, volatility, and write-clear semantics must be resolved from other generated artifacts or hardware documentation.
- Actual behavior for CM LUT programming, formatter configuration, OPP CRC capture, performance monitor sampling, DSC forwarding, ODM setup, and underflow recovery is implemented outside this header.
