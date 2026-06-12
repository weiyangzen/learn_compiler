# Chunk Research: chunk_6c4883bea9c0_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_sh_mask.h`
Line range: 19514-21923

## Scope

This chunk is a generated-style section of the AMD GC 9.4.3 shader/register mask header. It contains C preprocessor constants only: no functions, structs, enums, executable statements, include directives, or include-guard boundaries are visible in this range.

The range defines 2,172 `#define` macros under 238 visible register comment blocks. The macro API follows the standard AMD register-header convention: `REGISTER__FIELD__SHIFT` gives a field's low bit position, and `REGISTER__FIELD_MASK` gives the packed mask. Consumers normally combine these with matching `mm...` register address macros from `gc_9_4_3_offset.h` and common AMDGPU register field helpers.

## APIs And Data Defined

The chunk exports bitfield metadata for graphics pipeline state across SPI, CB, DB, PA, SC, SU, CL, and VGT blocks:

- Shader input/interpolation and export format fields: the slice starts with the final mask for `SPI_PS_INPUT_CNTL_19`, then defines complete repeated blocks for `SPI_PS_INPUT_CNTL_20` through `SPI_PS_INPUT_CNTL_31`, plus `SPI_VS_OUT_CONFIG`, `SPI_PS_INPUT_ENA`, `SPI_PS_INPUT_ADDR`, `SPI_INTERP_CONTROL_0`, `SPI_PS_IN_CONTROL`, `SPI_BARYC_CNTL`, `SPI_TMPRING_SIZE`, `SPI_SHADER_POS_FORMAT`, `SPI_SHADER_Z_FORMAT`, and `SPI_SHADER_COL_FORMAT`.
- Color blend and render target state: `CB_BLEND0_CONTROL` through `CB_BLEND7_CONTROL`, `CB_MRT0_EPITCH` through `CB_MRT7_EPITCH`, `CB_COLOR_CONTROL`, and the beginning of color target descriptors `CB_COLOR0_*` through `CB_COLOR3_DCC_CONTROL`. The color target blocks cover base addresses, high address extensions, dimensions, view slice/mip fields, format/type/swap/compression flags, color/FMASK swizzle modes, DCC control, CMASK/FMASK/DCC bases, and clear words.
- Depth, stencil, alpha, and HTILE state: `DB_DEPTH_CONTROL`, `DB_EQAA`, `DB_SHADER_CONTROL`, `DB_HTILE_SURFACE`, `DB_SRESULTS_COMPARE_STATE0`, `DB_SRESULTS_COMPARE_STATE1`, `DB_PRELOAD_CONTROL`, and `DB_ALPHA_TO_MASK`.
- Clip, transform, rasterization, and sample state: `PA_CL_CLIP_CNTL`, `PA_CL_VTE_CNTL`, `PA_CL_VS_OUT_CNTL`, `PA_CL_NANINF_CNTL`, `PA_STEREO_CNTL`, `PA_SU_POINT_SIZE`, `PA_SU_POINT_MINMAX`, `PA_SU_LINE_CNTL`, `PA_SC_LINE_STIPPLE`, `PA_SC_LINE_CNTL`, `PA_SC_AA_CONFIG`, `PA_SU_VTX_CNTL`, `PA_CL_GB_*_ADJ`, centroid priority registers, 16 `PA_SC_AA_SAMPLE_LOCS_PIXEL_*` blocks, AA mask registers, `PA_SC_SHADER_CONTROL`, binning controls, conservative rasterization control, `PA_SC_NGG_MODE_CNTL`, and over-rasterization-related setup.
- Primitive assembly, geometry, tessellation, streamout, and draw control: `CS_COPY_STATE`, `GFX_COPY_STATE`, point parameter registers, `VGT_DMA_BASE*`, `VGT_DRAW_INITIATOR`, `VGT_IMMED_DATA`, event initiators/address registers, output path and tessellation controls, group primitive/vector controls, GS mode/on-chip sizing, DMA size/index/instance controls, primitive ID controls, draw payload control, ESGS/GSVS ring item sizes and offsets, streamout buffer size/stride/offset registers 0-3, opaque streamout draw registers, shader stage enables, LS/HS config, GS vertex item sizes, tessellation factor parameters, GS instance count, vertex reuse/deallocation controls, and related enhance/reuse flags.

Several families are repeated by instance number. Important repeated layouts in this chunk include 12 pixel shader input controls, 8 blend controls, 8 MRT epitch registers, 4 streamout buffer groups, 16 AA sample-location registers, and color target descriptors for render targets 0-3. These suffixes are part of the exported macro API.

## Control Flow

There is no runtime control flow in this chunk. The file contributes compile-time constants that affect control flow indirectly when driver code constructs register packets or branches on decoded register fields.

Typical consuming flow:

1. A GC 9.4.3 implementation includes `gc_9_4_3_offset.h` for register addresses and `gc_9_4_3_sh_mask.h` for masks and shifts.
2. Code uses helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, or equivalent mask/shift expressions to pack values into a 32-bit register payload.
3. The packed payload is written through MMIO, command streams, or kernel/device queue manager programming paths.

The visible constants describe graphics state programming rather than algorithmic logic: shader input routing, interpolation, blend/depth/stencil behavior, primitive and tessellation setup, streamout sizing, sample positions, binning, conservative rasterization, and color target surface layout/compression.

## State And Data Effects

The chunk itself has no mutable state, performs no reads or writes, and allocates no storage. Its constants describe mutable hardware state in the GPU:

- SPI fields control pixel shader input selection, barycentric/interpolation behavior, shader export formats, and temporary ring sizing.
- CB fields control blend equations, render target formats, color target memory bases, CMASK/FMASK/DCC metadata bases, compression flags, clear words, and DCC encoding behavior.
- DB fields control depth/stencil tests, EQAA/sample behavior, HTILE preload/alignment, shader depth/export interaction, and alpha-to-mask state.
- PA/SC/SU/CL fields control clipping, viewport transform behavior, primitive filtering, line/point rasterization, sample positions, centroid priorities, binning, conservative rasterization, and NaN/Inf handling.
- VGT fields control draw initiation, DMA/index parameters, tessellation, geometry shader rings and on-chip grouping, streamout, shader stage enables, primitive IDs, vertex reuse, and deallocation distance.

Any incorrect constant here would not corrupt local memory in this header, but it could cause consumers to program the wrong hardware bits, preserve stale fields, or clear unrelated fields.

## Dependencies

- Direct GC 9.4.3 consumers visible in this tree include `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager_v9.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v1_2.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gc_9_4_3.c`, and `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_4_3.c`.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_offset.h` supplies the matching register address macros. This chunk supplies only field positions and masks.
- Common AMDGPU register helpers and token-pasting macros depend on exact spelling of the `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` forms.
- The values are ASIC-specific generated contract data. Similar register families exist in other GC generation headers, but GC 9.4.3 consumers must use this version's masks and shifts.

## Risks And Invariants

- Numeric fidelity is the primary invariant. A one-bit error in a mask or shift can silently program an unrelated hardware field.
- Macro names are part of the API. Renaming a register or field macro can break token-pasting users even if the numeric value is unchanged.
- Repeated instance blocks must remain layout-consistent. For example, `SPI_PS_INPUT_CNTL_20` through `31`, `CB_BLEND0_CONTROL` through `7`, streamout buffers 0-3, AA sample location quadrants, and `CB_COLOR0_*` through `CB_COLOR3_*` need matching suffixes and field layouts.
- Some fields intentionally consume all 32 bits, including many base, size, clear-word, data-register, and floating/scalar payload fields. Consumers must not assume every field is narrow.
- Reserved fields are visible in some registers such as `VGT_GS_MODE`; consumers should preserve or program them only according to the hardware contract.
- The chunk starts and ends inside register blocks, so local completeness checks must account for adjacent chunks.
- Manual edits to this generated-style header risk divergence from the authoritative hardware register database and from the matching offset header.

## Unresolved Cross-Chunk References

- Line 19514 is only `SPI_PS_INPUT_CNTL_19__ATTR1_VALID_MASK`; the rest of `SPI_PS_INPUT_CNTL_19` is in the previous chunk.
- The full header prologue, include guard, earlier register groups, and any generation metadata are outside this range.
- The chunk ends at line 21923 inside `CB_COLOR3_DCC_CONTROL`; later masks for that register and subsequent `CB_COLOR3_*` color target metadata are in the next chunk.
- Absolute MMIO addresses and register index/base metadata are not present here; they must be resolved through `gc_9_4_3_offset.h` or other generated register address headers.
- Actual programming paths for shader inputs, render target descriptors, depth/stencil, tessellation, streamout, sample locations, and binning are outside this chunk. The visible direct include sites show likely consumers, but this chunk alone does not identify every runtime path that references each macro.
