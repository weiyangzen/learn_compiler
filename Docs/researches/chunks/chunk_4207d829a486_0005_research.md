# Chunk Research: chunk_4207d829a486_0005

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h`
Line range: 9803-12229

## Scope

This chunk is a generated AMD GC 9.4.2 shader-engine register mask header segment. It contains C preprocessor constants only: no functions, structs, executable statements, runtime branches, or direct MMIO access. The visible API is a dense set of `#define` symbols that describe bit shifts and bit masks for SPI export state, SX blend state, color/depth buffer controls, primitive assembly, clipping/setup/rasterization controls, VGT geometry/tessellation/streamout state, antialias sample locations, binning/conservative-raster controls, and the beginning of repeated color-buffer target descriptors.

The range starts at line 9803 in the middle of `SPI_TMPRING_SIZE`: `SPI_TMPRING_SIZE__WAVES__SHIFT` and the register comment are immediately before this chunk, while `WAVESIZE__SHIFT` and both masks are visible here. It ends at line 12229 in the middle of `CB_COLOR5_INFO`: the first two late optimization masks are visible, while the final `FMASK_COMPRESSION_DISABLE`, `FMASK_COMPRESS_1FRAG_ONLY`, `DCC_ENABLE`, and `CMASK_ADDR_TYPE` masks plus the following `CB_COLOR5_ATTRIB` block are outside the requested range.

Within these 2,427 lines, there are 2,169 `#define` macros: 1,086 `__SHIFT` macros and 1,083 `_MASK` macros. The imbalance is caused by the partial boundary registers and by the range ending before all `CB_COLOR5_INFO` masks are emitted.

## APIs And Register Families

The exported API is the generated macro namespace consumed by AMDGPU register programming code. Each field normally appears as:

- `<REGISTER>__<FIELD>__SHIFT` for the least-significant bit position.
- `<REGISTER>__<FIELD>_MASK` for the field bit mask.

Major visible families:

- SPI pixel-shader export and temporary-ring fields. `SPI_TMPRING_SIZE` contributes temporary-ring wave sizing; `SPI_SHADER_POS_FORMAT`, `SPI_SHADER_Z_FORMAT`, and `SPI_SHADER_COL_FORMAT` expose position, depth, and color export formats for position exports and up to eight color exports.
- SX and CB blend/output state. `SX_PS_DOWNCONVERT`, `SX_BLEND_OPT_EPSILON`, `SX_BLEND_OPT_CONTROL`, and `SX_MRT0_BLEND_OPT` through `SX_MRT7_BLEND_OPT` define per-render-target downconvert, epsilon, optimization-disable, source/destination optimization, and blend combine fields. `CB_BLEND0_CONTROL` through `CB_BLEND7_CONTROL` define color/alpha blend factors, blend functions, separate-alpha enable, and enable flags for eight render targets. `CB_COLOR_CONTROL` contributes global color-buffer mode, degamma, and ROP3 fields.
- Color/depth shader interaction. `DB_DEPTH_CONTROL`, `DB_EQAA`, `DB_SHADER_CONTROL`, `DB_HTILE_SURFACE`, `DB_SRESULTS_COMPARE_STATE0/1`, and `DB_PRELOAD_CONTROL` expose depth/stencil enable and compare fields, EQAA sample controls, depth export and shader ordering controls, HTILE metadata properties, stencil/depth result compare state, and preload window fields.
- Clip/setup/rasterization state. `PA_CL_CLIP_CNTL`, `PA_CL_VTE_CNTL`, `PA_CL_VS_OUT_CNTL`, `PA_CL_NANINF_CNTL`, `PA_CL_OBJPRIM_ID_CNTL`, `PA_CL_NGG_CNTL`, and guard-band adjustment registers describe clipping, viewport transform enables, VS output counts, NaN/Inf handling, object/primitive ID behavior, and NGG clipping controls. `PA_SU_SC_MODE_CNTL`, `PA_SU_LINE_STIPPLE_CNTL`, `PA_SU_POINT_SIZE`, `PA_SU_POINT_MINMAX`, `PA_SU_LINE_CNTL`, `PA_SU_POLY_OFFSET_*`, `PA_SU_VTX_CNTL`, `PA_SU_PRIM_FILTER_CNTL`, `PA_SU_SMALL_PRIM_FILTER_CNTL`, and `PA_SU_OVER_RASTERIZATION_CNTL` define culling, polygon mode, stipple, point/line dimensions, polygon offsets, vertex quantization, primitive filtering, and over-rasterization behavior.
- VGT primitive, tessellation, geometry, DMA, and streamout state. This chunk includes `VGT_DRAW_INITIATOR`, DMA address/size/index/event controls, `VGT_OUTPUT_PATH_CNTL`, tessellation controls such as `VGT_HOS_*`, grouped primitive controls, `VGT_GS_MODE`, `VGT_GS_ONCHIP_CNTL`, GS/ES/VS ring offsets and item sizes, primitive ID controls, instance and draw-payload controls, `IA_MULTI_VGT_PARAM_BC`, `VGT_TESS_DISTRIBUTION`, `VGT_SHADER_STAGES_EN`, `VGT_LS_HS_CONFIG`, `VGT_TF_PARAM`, streamout buffer size/stride/offset/config registers, and `VGT_DISPATCH_DRAW_INDEX`.
- Scan converter and antialias controls. `PA_SC_MODE_CNTL_0/1`, `PA_SC_LINE_STIPPLE`, `PA_SC_LINE_CNTL`, `PA_SC_AA_CONFIG`, `PA_SC_AA_SAMPLE_LOCS_PIXEL_*`, `PA_SC_AA_MASK_*`, `PA_SC_SHADER_CONTROL`, `PA_SC_BINNER_CNTL_0/1`, `PA_SC_CONSERVATIVE_RASTERIZATION_CNTL`, and `PA_SC_NGG_MODE_CNTL` define viewport/scissor behavior, walk order, line rasterization, MSAA sample positions and masks, shader export controls, binning, conservative rasterization, and NGG mode fields.
- Repeated color-buffer target descriptors. Complete descriptor blocks are visible for `CB_COLOR0` through `CB_COLOR4`, and a partial block is visible for `CB_COLOR5`. Each complete target block includes base address and extension, `ATTRIB2`, `VIEW`, `INFO`, `ATTRIB`, `DCC_CONTROL`, CMASK/FMASK base and extension, clear words, and DCC base and extension. The partial `CB_COLOR5` block includes base, base extension, `ATTRIB2`, `VIEW`, and most of `INFO`.
- Simple full-width payload or scalar registers. Several registers are represented by a single full-width field, including `VGT_IMMED_DATA`, `VGT_EVENT_ADDRESS_REG`, point/line/tessellation scalar values, streamout sizes and offsets, guard-band adjustments, and color-buffer base/metadata/clear-word registers.

## Control Flow

There is no runtime control flow. The file's effective flow is declarative:

1. A comment names a hardware register.
2. One or more `__SHIFT` macros define field bit positions.
3. Matching `_MASK` macros define the bit ranges.
4. Repeated hardware instances are represented by repeated macro families, such as MRT0-7 blend blocks, AA sample-location quadrants, streamout buffers 0-3, and color targets 0-5.

The source ordering still carries maintenance value: output/blend state appears first, then depth/color controls, then PA/VGT geometry and rasterization state, then antialiasing/binning state, and finally repeated color-target descriptors. Consumers do not execute this order, but preprocessor names are global within a translation unit, so duplicate, missing, or incorrect macros would affect every driver path that includes this header.

## State

This header does not own mutable runtime state. It encodes compile-time knowledge about hardware register layouts.

Important encoded state includes:

- Pixel export formats and shader temporary-ring sizing, including per-position, Z, and color export format fields.
- Per-MRT color output state: downconversion, blend optimization epsilon/control, source/destination blend optimization, blend factors, blend combine functions, separate alpha, and blend enables.
- Depth/stencil and shader depth-export behavior: Z/stencil enables, compare functions, depth bounds, color writes on depth pass/fail, EQAA controls, coverage/mask/depth export, conservative Z export, POPS overlap sample count, and HTILE metadata layout fields.
- Pipeline assembly and rasterization state: culling, face orientation, polygon modes, viewport transform enables, clipping controls, point and line sizes, stipple controls, polygon offsets, primitive filtering, stereo controls, conservative rasterization, binning, sample masks, and sample locations.
- VGT geometry/tessellation/streamout state: draw initiator fields, primitive types, GS mode and on-chip control, ring offsets and item sizes, tessellation distribution and factors, shader-stage enable topology, LS/HS patch configuration, DMA/index controls, streamout buffer properties, and draw/instance identifiers.
- Color-target memory and compression layout: base addresses, 256-byte base extensions, mip dimensions, slice/mip view selection, color format and component semantics, DCC/CMASK/FMASK enable and addressing fields, sample/fragment counts, swizzle modes, resource type, RB/pipe alignment flags, DCC compression control, metadata bases, and clear values.

Because these are preprocessor definitions, an incorrect shift or mask silently changes how callers pack, clear, or test hardware register fields. The most sensitive state in this chunk is the repeated CB target layout, blend/depth controls, DCC/CMASK/FMASK address fields, and VGT/PA mode fields that alter primitive topology, culling, clipping, or rasterization.

## Dependencies

This chunk depends on generated-header context outside the requested lines:

- The include guard, provenance comments, register offset declarations, and earlier mask families are outside this chunk.
- Numeric register addresses are not defined here; companion generated offset headers for GC 9.4.2 are required to map these masks to actual MMIO or context-register addresses.
- Consumers need AMDGPU register access helpers and field-packing conventions, such as code that combines a value with `FIELD << SHIFT` and `MASK`, to apply these constants.
- Hardware semantics are not encoded here. Reset values, legal enum values, access permissions, packet/context ownership, write-one-to-clear behavior, reserved-bit rules, and ASIC-specific restrictions must come from hardware documentation or driver code.
- The repeated MRT, streamout, sample-location, and color-target families depend on external code selecting the correct instance number and programming related registers consistently.

## Risks And Edge Cases

- The chunk starts inside `SPI_TMPRING_SIZE`. Line 9803 has `WAVESIZE__SHIFT`, but `SPI_TMPRING_SIZE__WAVES__SHIFT` and the register comment are in the previous chunk. A merged report must join this boundary before treating `SPI_TMPRING_SIZE` as complete.
- The chunk ends inside `CB_COLOR5_INFO`. Lines 12202-12229 include all shifts and masks only through `BLEND_OPT_DISCARD_PIXEL`; remaining masks for FMASK compression, DCC enable, and CMASK address type are in the next chunk.
- Repeated register families are similar but not interchangeable. `CB_COLOR0` through `CB_COLOR4` are complete here, while `CB_COLOR5` is partial; blindly generating per-target tables from this chunk alone would under-report target 5 and omit targets 6-7.
- Field widths differ even when names repeat. Many base registers are full 32-bit `BASE_256B` fields, extension registers are 8-bit, view fields split slice and mip fields, and INFO/ATTRIB/DCC fields mix single-bit flags with multi-bit enums. Manual assumptions about uniform widths are unsafe.
- Several fields manipulate compression, metadata, alignment, and swizzle state (`DCC_ENABLE`, `CMASK_ADDR_TYPE`, `COLOR_SW_MODE`, `FMASK_SW_MODE`, `RB_ALIGNED`, `PIPE_ALIGNED`, DCC block sizes). Incorrect use can corrupt render-target interpretation or metadata layout.
- Reserved or opaque fields appear in control registers, such as reserved bits in `VGT_DRAW_INITIATOR`, `PA_SC_MODE_CNTL_1`, and other pipeline controls. The masks make these bits addressable, but driver code should not assign semantics without another source.
- Geometry and raster controls have high behavioral impact. Incorrect `VGT_SHADER_STAGES_EN`, `VGT_GS_MODE`, `VGT_TF_PARAM`, clip/cull/raster mode, sample-location, or conservative-raster masks can alter topology, visibility, interpolation, or sample coverage.
- The macro values use `L`-suffixed integer literals. Callers combining them with wider address or register value types should preserve unsigned width expectations and avoid sign-extension mistakes around high-bit masks such as `0x80000000L` and `0xFFFFFFFFL`.

## Unresolved Cross-Chunk References

- Previous chunk: the `SPI_TMPRING_SIZE` comment and `SPI_TMPRING_SIZE__WAVES__SHIFT` at lines 9801-9802, plus earlier SPI barycentric state ending immediately before this range.
- Previous chunks: include guard, generated-file metadata, register offset companions, and earlier shader/pipeline mask definitions that provide context for the SPI and SX state visible here.
- Next chunk: the remaining `CB_COLOR5_INFO` masks after line 12229, the rest of the `CB_COLOR5` descriptor block, and later `CB_COLOR6`/`CB_COLOR7` or additional color-buffer families if present.
- Other generated headers: GC 9.4.2 offset and base-index headers are required to use these field masks against actual register addresses.
- Driver call sites: the AMDGPU code that decides legal values, programs related registers together, and handles ASIC-specific differences is outside this chunk, so this report cannot confirm which fields are active in each runtime path.
