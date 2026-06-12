# Chunk Research: chunk_623f1b917214_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_sh_mask.h`
Line range: 24878-27479

## Scope

This chunk is a generated AMD DCN 2.1 register shift/mask header slice. It contains preprocessor constants only: no functions, structs, runtime branches, or direct register reads/writes. The constants define bit positions (`__SHIFT`) and bit masks (`_MASK`) for fields in several display controller register address blocks. In practice these macros are an ABI-like compile-time contract consumed by AMDGPU/DC register programming code together with matching register-offset headers.

The chunk starts in the middle of the `MPC_OUT3_CSC_*` output color space conversion coefficient block, covers full OPP/ABM/ODM-related mask banks, and ends inside the beginning of the `OTG0` timing generator block.

## APIs And Macro Surface

The exported surface is a large set of C preprocessor names of the form:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Visible macro families include:

- `MPC_OUT3_CSC_C23_C24_A` through `MPC_OUT3_CSC_C33_C34_B`, defining 16-bit packed output CSC coefficient fields for MPC output 3. The preceding chunk owns earlier coefficients in this same bank.
- `DC_PERFMON15_*`, defining performance counter control, state, counter value, interrupt status/ack, high/low readback, and run/stop selection fields for an MPC-side perfmon instance.
- `BL1_PWM_*` and `DC_ABM1_*`, defining backlight PWM levels, ABM enable/control bits, grouped/double-buffered register locks, adaptive contrast enhancement coefficients/thresholds, histogram/luma/statistical readback, sample-rate controls, and ABM master lock bits.
- `FMT0_*` through `FMT5_*`, defining six output formatter instances. Each instance has matching clamp, dynamic expansion, control, bit-depth/dither, random seed/offset, clamp control, side-by-side stereo, 4:2:0 memory power, and 4:2:2 edge-control fields.
- `DPG0_*` through `DPG5_*`, defining display pattern generator enable/mode/dynamic range/depth/resolution, ramp, dimensions, colors, segment offsets, and double-buffer status for six output pipes.
- `OPPBUF0_*` through `OPPBUF5_*`, defining active width, display segmentation, overlap pixels, pixel repetition, double-buffer pending, stereo/3D spacing, dummy data, and padded pixel fields.
- `OPP_PIPE0_*` through `OPP_PIPE5_*`, defining pipe clock enable/on and digital bypass fields.
- `OPP_PIPE_CRC0_*` through `OPP_PIPE_CRC5_*`, defining OPP pipe CRC enable, continuous/one-shot behavior, stereo/interlace/pixel/source selection, CRC masks, and result fields.
- `OPP_TOP_CLK_CONTROL`, defining top-level OPP clock gate/enable/on fields.
- `DSCRM0_*` through `DSCRM5_*`, defining DSC forward configuration fields for mapping or forwarding compressed-display data paths.
- `DC_PERFMON16_*`, defining a second perfmon bank analogous to `DC_PERFMON15_*`, associated with the OPP-side perfmon address block.
- `ODM0_*` through `ODM5_*`, defining OPTC input/ODM global control, underflow status/interrupt/clear bits, data source segment selection, DSC/data format, bytes-per-pixel, width/slice width, input clock control, memory select, and spare registers.
- The beginning of `OTG0_*`, defining horizontal/vertical totals, blanking, sync A, horizontal timing divide-by-2, dynamic refresh-rate vertical-total controls, vertical-total interrupt status, vsync nominal status, and initial vertical blank/sync fields.

All constants use integer literal masks, typically suffixed with `L`; fields are packed into 32-bit registers with common layouts such as low 16 bits plus high 16 bits, single-bit controls, 13- to 15-bit timing fields, or full 32-bit values.

## Control Flow

There is no executable control flow in this chunk. The relevant logical flow is imposed by users of these symbols:

1. Driver code selects a register offset from a matching generated register header.
2. Driver code composes a value by shifting field values by the `__SHIFT` constants and applying the `_MASK` constants.
3. The composed value is written to DCN hardware registers through AMDGPU display register access helpers.
4. Status/readback fields use the same constants to isolate hardware state, pending updates, interrupt status, CRC results, luma/histogram statistics, or clock state.

Within the chunk, register blocks are ordered by display pipeline hardware hierarchy rather than by C dependency: MPC perfmon, OPP ABM, repeated OPP instances, OPP top/DSC routing, OPP perfmon, ODM inputs, then OTG0 timing. The repeated instance banks (`FMTn`, `DPGn`, `OPPBUFn`, `OPP_PIPE n`, `OPP_PIPE_CRCn`, `ODMn`) are structurally identical except for the numeric prefix.

## State Model

No C state is declared, but the macros describe hardware state fields:

- Perfmon state: event selection, counted value type, counter states for counters 0-7, run-enable start/stop sources, count-off interrupt controls, interrupt status/ack bits, and high/low counter values.
- Backlight/ABM state: ambient/user/target/current/final/minimum PWM levels, ABM enable bits, update sample rates, grouped register locks, adaptive contrast coefficient and threshold double-buffer controls, luma sums, min/max luma, filtered luma, pixel counts, histogram bin shifts/results, and master locks.
- Formatter state: clamp bounds, dynamic expansion mode, pixel encoding/subsampling, PTI/stereo controls, double-buffer pending status, truncation and spatial/temporal dither configuration, random seeds, color offsets, low-power memory state, and edge pixel handling.
- Pattern-generator state: test pattern enable/mode, active dimensions, ramp/color data, segment offsets, and double-buffer status.
- OPP buffer/pipe/CRC state: segmentation and 3D padding configuration, clock enable/on status, digital bypass, CRC setup, and readback result words.
- ODM/OPTC input state: soft reset, underflow interrupts and latched/current underflow status, segment source selection, data/DSC format, DSC bytes-per-pixel, segment and slice widths, input clock state, and memory/spare configuration.
- OTG0 timing state: horizontal and vertical totals, blanking windows, sync pulse positions/polarity, timing divide mode, vertical total min/max/mid selection for dynamic refresh behavior, and vertical total/vsync interrupt status.

Several state fields are update-synchronized or status-like: `*_DOUBLE_BUFFER_PENDING`, `*_REG_UPDATE_PENDING`, `*_LOCK`, `*_READBACK_DB_REG_VALUE_EN`, `*_INT_STATUS`, `*_ACK`, `*_CLEAR`, and clock `*_ON` bits. Users must preserve the hardware semantics of these fields; the header only exposes bit positions.

## Dependencies

This chunk depends on the rest of `dcn_2_1_0_sh_mask.h` for a complete generated mask namespace. It also depends on matching generated register address headers, usually nearby `dcn_2_1_0_offset.h` or register-list headers, because masks are useful only when paired with the correct MMIO register address.

Downstream users are expected to be AMDGPU display/DC code paths under `drivers/gpu/drm/amd/display` and related ASIC register helper macros. Common dependencies are generated register programming macros that combine register names, field masks, and shifts. Because this is an include file, build dependencies are compile-time C preprocessor inclusion rather than link-time symbol references.

The hardware dependency is DCN 2.1 register layout. These masks must match the ASIC specification and the corresponding offset/header generation source. Any manual edit risks desynchronizing software from hardware.

## Risks

- Incorrect masks or shifts can cause writes to adjacent hardware fields, leading to display timing failures, broken color output, missed interrupts, CRC misreads, ABM/backlight glitches, underflow handling errors, or clock/control misconfiguration.
- Repeated pipe-instance blocks are highly copy/paste-like. A single instance prefix mismatch, such as an `FMT4` mask in an `FMT5` block, would compile cleanly but program the wrong logical field if consumed by generated helper tables.
- Boundary splits are dangerous for chunk research and generated validation: this chunk starts after part of the `MPC_OUT3_CSC_C21_C22_A` block and ends before the rest of `OTG0` trigger/timing definitions, so completeness cannot be judged from this slice alone.
- Many registers have write-one-to-clear, interrupt ack, pending, lock, or readback-select semantics inferred by field names. Mask constants do not encode access type, reset value, or sequencing constraints.
- Full-width masks such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` rely on downstream code using appropriate unsigned/register-width types. Signed-long interpretation varies by architecture, though kernel register helper conventions generally handle these as bit masks.
- The generated-style naming is an implicit API. Renaming, deduplicating, or "simplifying" these macros would break call sites that include the exact hardware field names.

## Unresolved Cross-Chunk References

- The beginning of this chunk continues `MPC_OUT3_CSC_*` definitions from the previous chunk. Earlier `MPC_OUT3_CSC_C11_C12_A`, `C13_C14_A`, and `C21_C22_A` lines are only partially visible or outside this range.
- The `DC_PERFMON15_*` and `DC_PERFMON16_*` banks are individual instances in a larger perfmon namespace. Other perfmon instances and shared event encodings are outside this chunk.
- The OPP pipe families are complete for instances 0-5 inside this chunk, but the matching register offsets and any instance aggregation tables are outside this chunk.
- The `ODM0`-`ODM5` mask banks are visible here, but the surrounding OPTC/ODM timing generator definitions continue beyond this slice.
- The chunk ends at `OTG0_OTG_V_SYNC_A` masks. `OTG0_OTG_V_SYNC_A_CNTL`, trigger controls, additional timing/vertical interrupt registers, and later OTG instances are in the following chunk.
- Access semantics, reset values, legal enum values, and sequencing constraints are not represented in this mask header and must be resolved from hardware documentation or higher-level driver code.
