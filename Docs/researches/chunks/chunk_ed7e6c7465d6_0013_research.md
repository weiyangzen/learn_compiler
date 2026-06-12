# Chunk Research: chunk_ed7e6c7465d6_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h`
Line range: 30196-32581

## Scope

This chunk is a middle slice of the generated GFX 12.1.0 GC shader-mask header. It contains C preprocessor `#define` constants for register field shifts and masks. The range is data-only header content: there are no functions, structs, enums, inline helpers, branches, or executable statements.

The chunk begins inside the `SPI_PS_INPUT_CNTL_23` register definition, carrying only its trailing mask macros, then covers complete register-field blocks for late SPI pixel-shader inputs, SX blend/downconvert controls, CB blend and render-target state, PA clip/setup/scissor/rasterization state, DB/VGT/GE helpers, PA_SC HiZ/HiS/binning/AA/VRS state, repeated `CB_COLOR[0-7]` target state, and the start of the `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_pfvf_padec` address-block section. It ends immediately after the first `PA_SC_ENHANCE_3` shift macro.

## APIs And Data Defined

- The public API surface is a generated set of macros named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- Shift macros hold bit positions, for example `SPI_PS_INPUT_CNTL_24__OFFSET__SHIFT 0x0` and `PA_SC_ENHANCE_2__NULL_PRIM_BREAK_BATCH_LIMIT__SHIFT 0x1b`.
- Mask macros hold unshifted register bit masks with an `L` integer suffix, for example `SPI_PS_INPUT_CNTL_24__OFFSET_MASK 0x0000003FL`, `CB_COLOR0_INFO__FORMAT_MASK 0x0000003FL`, and `PA_SC_ENHANCE_2__NULL_PRIM_BREAK_BATCH_LIMIT_MASK 0x38000000L`.
- The chunk has 2,179 visible `#define` lines. Most complete register blocks define each field twice: one shift macro and one mask macro.
- `SPI_PS_INPUT_CNTL_23` is partial in this chunk: only the trailing mask macros for `DEFAULT_VAL`, `FLAT_SHADE`, `ROTATE_PC_PTR`, `PRIM_ATTR`, `DUP`, `FP16_INTERP_MODE`, `USE_DEFAULT_ATTR1`, `DEFAULT_VAL_ATTR1`, `ATTR0_VALID`, and `ATTR1_VALID` are visible.
- `PA_SC_ENHANCE_3` is partial in this chunk: only `PA_SC_ENHANCE_3__FORCE_USE_OF_SC_CENTROID_DATA__SHIFT` is visible.

Major complete register families visible in the range:

- SPI pixel shader interpolation and scratch state: `SPI_PS_INPUT_CNTL_24` through `SPI_PS_INPUT_CNTL_31`, `SPI_BARYC_SSAA_CNTL`, `SPI_TMPRING_SIZE`, `SPI_GFX_SCRATCH_BASE_LO`, and `SPI_GFX_SCRATCH_BASE_HI`.
- SX shader export/color-output controls: `SX_PS_DOWNCONVERT_CONTROL`, `SX_PS_DOWNCONVERT`, `SX_BLEND_OPT_EPSILON`, `SX_BLEND_OPT_CONTROL`, and `SX_MRT0_BLEND_OPT` through `SX_MRT7_BLEND_OPT`.
- CB blend and color write controls: `CB_BLEND0_CONTROL` through `CB_BLEND7_CONTROL`, `CB_TARGET_MASK`, `CB_SHADER_MASK`, and `CB_COLOR_CONTROL`.
- PA clip/setup/raster state: point radius/size registers, `PA_CL_CLIP_CNTL`, `PA_CL_VTE_CNTL`, `PA_CL_VS_OUT_CNTL`, `PA_SU_SC_MODE_CNTL`, `PA_CL_NANINF_CNTL`, line stipple, primitive filtering, over-rasterization, stereo, VRS, point/line size, scissor mode, and polygon offset fields.
- Geometry and VGT helpers: `GE_MAX_OUTPUT_PER_SUBGROUP`, `GE_SE_ENHANCE`, `VGT_REUSE_OFF`, `VGT_DRAW_PAYLOAD_CNTL`, `VGT_GS_MAX_VERT_OUT`, `VGT_GS_INSTANCE_CNT`, and `GE_NGG_SUBGRP_CNTL`.
- DB and PA_SC depth/raster backing state: `DB_HTILE_SURFACE`, `DB_SRESULTS_COMPARE_STATE0/1`, `PA_SC_HIZ_*`, `PA_SC_HIS_*`, `PA_SC_HISZ_*`, `PA_SC_BINNER_*`, `PA_SC_NGG_MODE_CNTL`, `PA_SC_CONSERVATIVE_RASTERIZATION_CNTL`, `PA_SC_SHADER_CONTROL`, and `PA_SC_SAMPLE_PROPERTIES`.
- Multisample and centroid programming: `PA_SC_AA_CONFIG`, `PA_SC_CENTROID_PRIORITY_0/1`, sixteen `PA_SC_AA_SAMPLE_LOCS_PIXEL_*` blocks, and two `PA_SC_AA_MASK_*` blocks.
- Render-target surface state repeated for targets 0 through 7: `CB_COLORn_BASE`, `VIEW`, `VIEW2`, `ATTRIB`, `FDCC_CONTROL`, `ATTRIB2`, `ATTRIB3`, `BASE_EXT`, `INFO`, and `CB_MEMn_INFO`.
- PA_SC/VRS/enhancement controls in the later address block: `PA_SC_VRS_SURFACE_CNTL`, `PA_SC_ENHANCE`, `PA_SC_ENHANCE_1`, and `PA_SC_ENHANCE_2`.

## Control Flow

There is no runtime control flow in this chunk. The only "flow" is preprocessor name resolution by downstream C code:

1. A GC 12.1.0 source file includes this header together with the matching register offset header.
2. Register programming code selects a symbolic register and field name, commonly through token-pasting macros.
3. The `__SHIFT` and `_MASK` constants are used to encode, decode, or update individual fields in a 32-bit register value before MMIO packet emission or register writes.
4. Hardware consumes the resulting register state in shader interpolation, primitive setup, rasterization, binning, blending, color target, compression, HiZ/HiS, VRS, and out-of-order PA_SC paths.

Bad constants in this chunk therefore affect execution indirectly: software will still compile and follow the same C control flow, but it can program the wrong hardware bits.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants describe bit layout for hardware state registers. Consumers use them to form register values for GPU command streams or direct register programming.
- Visible state domains include pixel-shader input interpolation defaults, barycentric SSAA behavior, scratch/ring sizing, downconvert format mapping, blend optimization, render target blending, target write masks, clip/cull/VTE controls, vertex-output sideband enables, primitive filtering, line/point/stipple state, MSAA sample positions, binner thresholds, conservative rasterization, shader/raster arbitration, color target layout/compression/format metadata, temporal memory hints, VRS cache/surface controls, and PA_SC enhancement toggles.
- Repeated target blocks encode independent state for MRT/color targets 0 through 7. The field layouts are intentionally regular across instances, but each macro name is instance-specific and must not be collapsed unless consuming code already abstracts over target number.
- Many fields are single-bit disables/enables, while others are packed multi-bit fields such as color formats, blend functions, sample locations, binning limits, base-address fragments, and PA_SC threshold fields.

## Dependencies

- This header depends on C preprocessor inclusion by AMDGPU GC/GFX code. It provides no include guard or declarations in this specific range; the guard and top-level context are outside the chunk.
- It is paired with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_offset.h`, which supplies register offsets/names corresponding to these field definitions.
- Consumers typically also depend on AMD register helper macros such as field-preparation, field-update, and packet/register-table macros that paste register and field names into `__SHIFT` and `_MASK` symbols.
- Hardware semantics come from the GC 12.1.0 register specification or generator database, not from this header. The header only encodes numeric bit positions and masks.
- Neighbor ASIC headers for related GC versions may share similar register names, but this file is the GC 12.1.0 contract and should not be mechanically substituted with another version.

## Risks And Invariants

- The main invariant is exact fidelity to the generated register map. A one-bit error in either a shift or mask can silently corrupt register programming.
- For complete field definitions, shift and mask must agree. A mask should cover the bit range implied by the shift and field width; generated multi-bit fields such as sample locations, format fields, and binner thresholds are especially sensitive.
- Macro names are part of the API. Token-pasting consumers require exact spelling, register instance numbers, double-underscore placement, and `_MASK`/`__SHIFT` suffixes.
- Repeated blocks must remain instance-aligned. The `CB_BLENDn`, `SX_MRTn`, `CB_COLORn`, and `CB_MEMn` groups are highly repetitive, so copy/regeneration errors can compile while programming the wrong target or field.
- The `CB_COLORn_BASE` and `CB_COLORn_BASE_EXT` macros expose base-address fragments. Misencoding these fields can redirect render targets or compression metadata to the wrong memory.
- PA_SC and binner enhancement controls include many negative-sense fields named `DISABLE_*` plus reserved fields. Treating names as positive enables, or writing nonzero reserved bits without matching hardware guidance, can change rasterization, batching, synchronization, or performance behavior.
- Reserved/ECO/spare fields appear in `DB_HTILE_SURFACE`, `PA_SC_BINNER_CNTL_*`, `PA_SC_ENHANCE_1`, and `PA_SC_ENHANCE_2`. They should be preserved as generated and not repurposed without the authoritative register spec.
- This line range is not a standalone syntactic or semantic unit. It starts and ends in the middle of register groups, so chunk-local completeness checks must account for neighboring chunks.

## Unresolved Cross-Chunk References

- Lines before 30196 contain the earlier `SPI_PS_INPUT_CNTL_23` field shifts and the first mask macro(s); this chunk only sees its trailing masks.
- Lines after 32581 contain the remainder of `PA_SC_ENHANCE_3`, including its remaining shifts and corresponding masks.
- The opening license, include guard, and earlier generated context for `gc_12_1_0_sh_mask.h` are outside this range.
- The matching offset header and all C code that writes these registers are outside this chunk, so this report cannot verify which visible fields are actively used by AMDGPU paths.
- The register generator/source database and hardware reference material are not present here, so the reason for reserved bits, ECO spares, field gaps, and address-block transition at line 32395 remains external.
