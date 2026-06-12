# Chunk Research: chunk_45f455bc9036_0019

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h`, lines 44307-46782.

## Scope

This chunk is a generated-style ASIC register shift/mask header segment for AMD DCN 3.0.2 display hardware. It contains preprocessor constants only: no functions, structs, executable statements, or inline APIs. The constants encode bit positions (`__SHIFT`) and bit masks (`_MASK`) for display stream compressor blocks, display performance counters, and the first display writeback block.

The range includes 2,136 `#define` entries: 1,067 shift constants and 1,069 mask constants, plus register-group comments and address-block comments. The range starts in the tail of `DSCC1_DSCC_INTERRUPT_CONTROL_STATUS` and ends mid-group in `DWB_OGAM_RAMA_REGION_10_11`.

## APIs and Register Surfaces

The public surface of this chunk is the macro namespace consumed by DC register helper tables. The macros follow these patterns:

- `REGISTER__FIELD__SHIFT` for the field LSB index.
- `REGISTER__FIELD_MASK` for the field mask in a 32-bit register word.
- Instance-prefixed DSC namespaces such as `DSCC1_`, `DSCC2_`, `DSCC3_`, `DSCC4_`, `DSCCIF2_`, `DSCCIF3_`, `DSCCIF4_`, and `DSC_TOP2_` through `DSC_TOP4_`.
- Uninstanced DWB/FC namespaces such as `DWB_ENABLE_CLK_CTRL__DWB_ENABLE__SHIFT` and `FC_MODE_CTRL__FC_FRAME_CAPTURE_EN_MASK`.
- Performance monitor namespaces `DC_PERFMON20` through `DC_PERFMON24`.

The DSC-related surface covers:

- Tail of `DSCC1_DSCC_INTERRUPT_CONTROL_STATUS`: four interrupt-enable masks for rate-control buffer model overflow.
- `DSCC1_DSCC_PPS_CONFIG0` through `DSCC1_DSCC_PPS_CONFIG22`: DSC picture parameter set fields, including DSC version, picture and slice dimensions, bits per pixel/component, chunk size, line buffer depth, rate-control thresholds, quantization ranges, BPG offsets, and native 4:2:2/4:2:0 flags.
- `DSCC1_DSCC_MEM_POWER_CONTROL`, DSC error counters, max absolute error registers, rate buffer max fullness, and rate-control buffer max fullness.
- Complete repeated register/field definitions for DSC instances 2, 3, and 4: `DSC_TOP*_DSC_TOP_CONTROL`, `DSC_TOP*_DSC_DEBUG_CONTROL`, `DSCCIF*_DSCCIF_CONFIG*`, `DSCC*_DSCC_CONFIG*`, `DSCC*_DSCC_STATUS`, interrupt status/control, PPS config, memory power, error, and fullness registers.

The perfmon surface covers five monitor blocks:

- `DC_PERFMON20` for the DSC1 perfmon address block.
- `DC_PERFMON21` for DSC2.
- `DC_PERFMON22` for DSC3.
- `DC_PERFMON23` for DSC4.
- `DC_PERFMON24` for DWB0.

Each perfmon block defines fields for `PERFCOUNTER_CNTL`, `PERFCOUNTER_CNTL2`, `PERFCOUNTER_STATE`, `PERFMON_CNTL`, `PERFMON_CNTL2`, `PERFMON_CVALUE_INT_MISC`, `PERFMON_CVALUE_LOW`, `PERFMON_HI`, and `PERFMON_LOW`.

The DWB writeback surface covers:

- Top-level enable/clock and memory-power controls: `DWB_ENABLE_CLK_CTRL`, `DWB_MEM_PWR_CTRL`.
- Frame-capture controls: `FC_MODE_CTRL`, `FC_FLOW_CTRL`, `FC_WINDOW_START`, `FC_WINDOW_SIZE`, `FC_SOURCE_SIZE`.
- Update, CRC, output, host-read, overflow, backpressure, and soft-reset registers.
- Color-processing controls: HDR multiplier, gamut remap mode and coefficient format, remap matrix A/B coefficients.
- Output gamma controls: `DWB_OGAM_CONTROL`, LUT index/data/control, RAM A start/end/base/slope/offset controls for B/G/R channels, and RAM A region descriptors from `DWB_OGAM_RAMA_REGION_0_1` through the first two shift fields of `DWB_OGAM_RAMA_REGION_10_11`.

## Control Flow

There is no runtime control flow in this header chunk. Control flow is indirect through macro expansion:

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn302/dcn302_resource.c` includes `dcn/dcn_3_0_2_sh_mask.h` and builds static shift/mask tables.
- `dsc_shift` and `dsc_mask` are initialized with `DSC_REG_LIST_SH_MASK_DCN20(__SHIFT)` and `DSC_REG_LIST_SH_MASK_DCN20(_MASK)`.
- `dwbc30_shift` and `dwbc30_mask` are initialized with `DWBC_COMMON_MASK_SH_LIST_DCN30(__SHIFT)` and `DWBC_COMMON_MASK_SH_LIST_DCN30(_MASK)`.
- `dcn302_dsc_create()` passes those DSC register, shift, and mask tables into `dsc2_construct()`.
- `dcn302_dwbc_create()` passes the DWB register, shift, and mask tables into `dcn30_dwbc_construct()`.

At runtime, the constructed DSC and DWB objects use the generic DC register helpers (`REG_SET`, `REG_UPDATE`, `REG_GET`, and related helpers) to combine these masks and shifts with MMIO register offsets from `dcn_3_0_2_offset.h`.

## State

The chunk does not allocate or mutate C state. It defines compile-time constants that become fields in static state elsewhere:

- `struct dcn20_dsc_shift` and `struct dcn20_dsc_mask` for DSC field packing/unpacking.
- `struct dcn30_dwbc_shift` and `struct dcn30_dwbc_mask` for DWB field packing/unpacking.
- Perfmon constants available for any table or helper that references the corresponding DC performance monitor fields.

Hardware state represented by the constants includes DSC PPS programming state, DSC interrupt and error state, DSC/DWB memory-power state, perfmon counter state, writeback capture configuration, CRC state, overflow/backpressure status, gamut remap coefficients, and DWB output-gamma LUT/RAM programming.

## Dependencies

Primary dependencies visible from this chunk:

- `dcn_3_0_2_offset.h` supplies the matching register offsets and base indices. The shift/mask macros in this chunk are only meaningful when paired with those offsets.
- `dcn302_resource.c` includes this header and maps the macros into resource-specific register tables.
- `dcn20_dsc.h` defines `DSC_REG_LIST_DCN20()` and `DSC_REG_LIST_SH_MASK_DCN20()`, which expect compatible `DSC_TOP*`, `DSCC*`, and `DSCCIF*` macro names.
- `dcn30_dwb.h` defines `DWBC_COMMON_REG_LIST_DCN30()` and `DWBC_COMMON_MASK_SH_LIST_DCN30()`, which expect compatible `DWB_*` and `FC_*` macro names.
- `reg_helper.h` and the DC register access macros depend on masks and shifts having correct width and alignment.

The chunk also depends structurally on adjacent chunks in the same generated file because some logical register groups are split by the requested line range.

## Risks

- Because this is hardware register metadata, an incorrect mask or shift can silently program the wrong bitfield, corrupt adjacent hardware fields, or make status reads misleading.
- Many DSC register groups are repeated across instances. A copy/generation error in one instance can affect only a subset of display stream compressor blocks, making failures instance-specific and hard to diagnose.
- The DSC PPS fields encode protocol-sensitive DSC parameters. Wrong values in width, slice, rate-control, QP, BPG, or native-format fields can produce link/display corruption rather than a simple software failure.
- The interrupt status/control masks include both occurrence bits and interrupt-enable bits in the same register namespace; using an enable mask where a status mask is expected, or vice versa, would change interrupt behavior.
- DWB gamma and gamut remap fields are densely packed color-pipeline controls. Mask/shift mismatches can cause visible color errors or broken writeback output.
- The chunk is partially bounded through logical register groups, so any automated consumer or research merge must preserve context from neighboring chunks for complete definitions.

## Unresolved Cross-Chunk References

- Lines 44307-44310 are the last four masks for `DSCC1_DSCC_INTERRUPT_CONTROL_STATUS`; the corresponding comment, shifts, and earlier status/enable masks are in the previous chunk.
- The chunk begins with DSC instance 1 PPS and diagnostic definitions but does not include the beginning of the DSC1 top/config/status group, which is also in the previous chunk.
- Lines 46780-46782 start `DWB_OGAM_RAMA_REGION_10_11` and include only two shift definitions. The remaining shift definitions and all masks for that register continue in the next chunk.
- The DWB OGAM region sequence is incomplete in this chunk: `RAMA_REGION_12_13` onward and all RAM B OGAM region/control definitions are expected in later chunks.
- The offset definitions for every register are external to this chunk in `dcn_3_0_2_offset.h`; this chunk alone cannot determine MMIO addresses.
- The exact runtime use sites for every perfmon field are not visible here; this chunk only exposes the `DC_PERFMON20` through `DC_PERFMON24` bitfield constants.
