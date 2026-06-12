# Chunk Research: chunk_7f3c0d0154b4_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h`
Line range: 14712-17184

## Scope

This chunk is a middle slice of the generated AMD GC 9.0 shader/register bitfield mask header. It contains C preprocessor constants only: no functions, structs, enums, executable statements, or include-guard boundaries are visible in this range.

The range defines 2,159 `#define` entries. The API convention is the standard AMD register-field format: `REGISTER__FIELD__SHIFT` gives the low bit position for a field, and `REGISTER__FIELD_MASK` gives the packed mask. Consumers combine these macros with matching register address macros from `gc_9_0_offset.h` and field helper macros such as `REG_SET_FIELD` and `REG_GET_FIELD`.

## APIs And Data Defined

The chunk exports compile-time bitfield metadata for graphics context and shader pipeline registers:

- Color output masks: the slice starts inside `CB_SHADER_MASK`, providing output 2-7 shift values and output 0-7 masks. The register heading and output 0-1 shift entries are just before this chunk.
- Scissor, viewport, and depth range registers: generic scissor top-left/bottom-right fields, coherent destination base registers, `PA_SC_VPORT_SCISSOR_0_TL/BR` through `PA_SC_VPORT_SCISSOR_15_TL/BR`, and `PA_SC_VPORT_ZMIN_0/ZMAX_0` through `PA_SC_VPORT_ZMIN_15/ZMAX_15`.
- Raster and screen distribution registers: `PA_SC_RASTER_CONFIG`, `PA_SC_RASTER_CONFIG_1`, `PA_SC_SCREEN_EXTENT_CONTROL`, `PA_SC_TILE_STEERING_OVERRIDE`, vertical and horizontal grid registers, and command/context identity registers `CP_PERFMON_CNTX_CNTL`, `CP_PIPEID`, `CP_RINGID`, and `CP_VMID`.
- Color, blend, depth, and stencil state: blend constants `CB_BLEND_RED/GREEN/BLUE/ALPHA`, `CB_DCC_CONTROL`, `DB_STENCIL_CONTROL`, front/back stencil ref/mask registers, `SX_PS_DOWNCONVERT`, `SX_BLEND_OPT_EPSILON`, `SX_BLEND_OPT_CONTROL`, `SX_MRT0_BLEND_OPT` through `SX_MRT7_BLEND_OPT`, `CB_BLEND0_CONTROL` through `CB_BLEND7_CONTROL`, MRT epitch registers, `DB_DEPTH_CONTROL`, `DB_EQAA`, `CB_COLOR_CONTROL`, and `DB_SHADER_CONTROL`.
- Viewport transform and clip plane state: 16 full sets of `PA_CL_VPORT_XSCALE/XOFFSET/YSCALE/YOFFSET/ZSCALE/ZOFFSET` macros, plus user clip-plane coefficient registers `PA_CL_UCP_0_X/Y/Z/W` through `PA_CL_UCP_5_X/Y/Z/W`.
- Shader input, interpolation, and export state: `SPI_PS_INPUT_CNTL_0` through `SPI_PS_INPUT_CNTL_31`, `SPI_VS_OUT_CONFIG`, `SPI_PS_INPUT_ENA`, `SPI_PS_INPUT_ADDR`, `SPI_INTERP_CONTROL_0`, `SPI_PS_IN_CONTROL`, `SPI_BARYC_CNTL`, `SPI_TMPRING_SIZE`, `SPI_SHADER_POS_FORMAT`, `SPI_SHADER_Z_FORMAT`, and `SPI_SHADER_COL_FORMAT`.
- Draw, DMA, and primitive assembly state: `VGT_MULTI_PRIM_IB_RESET_INDX`, `VGT_DMA_BASE_HI`, `VGT_DMA_BASE`, `VGT_DRAW_INITIATOR`, `VGT_IMMED_DATA`, `VGT_EVENT_ADDRESS_REG`, `VGT_OUTPUT_PATH_CNTL`, `VGT_HOS_CNTL`, tessellation min/max/reuse-depth registers, and the first entries of `VGT_GROUP_PRIM_TYPE`.
- Rasterization, clipping, point/line, and NGG-facing controls: `PA_CL_POINT_*`, `PA_CL_CLIP_CNTL`, `PA_SU_SC_MODE_CNTL`, `PA_CL_VTE_CNTL`, `PA_CL_VS_OUT_CNTL`, `PA_CL_NANINF_CNTL`, line stipple registers, primitive filter controls, `PA_CL_OBJPRIM_ID_CNTL`, `PA_CL_NGG_CNTL`, `PA_SU_OVER_RASTERIZATION_CNTL`, `PA_SU_POINT_SIZE`, `PA_SU_POINT_MINMAX`, and `PA_SU_LINE_CNTL`.

Several register families are intentionally repeated by hardware instance number. The repeated layouts are part of the exported macro API: 16 viewport scissors, 16 viewport Z ranges, 16 viewport transform sets, 32 pixel shader input controls, 8 MRT blend optimization registers, 8 color blend control registers, and 8 MRT epitch registers.

## Control Flow

There is no runtime control flow in this chunk. The macros affect control flow only indirectly when included C code assembles or decodes hardware register values.

Typical consuming flow:

1. A GC 9.0 implementation file includes `gc_9_0_offset.h` for `mm...` register addresses and `gc_9_0_sh_mask.h` for field masks and shifts.
2. Driver code uses token-pasting helpers such as `REG_SET_FIELD(value, REGISTER, FIELD, field_value)` or manual mask/shift expressions.
3. The resulting 32-bit value is written to GPU MMIO/context registers or decoded from hardware state.

Within this range, the described hardware programming paths cover graphics state setup rather than software scheduling logic: viewport/scissor setup, raster backend mapping, shader input interpolation, blend/depth/stencil state, clip and vertex transform behavior, primitive filtering, draw initiation, and tessellation/primitive grouping control.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants describe mutable GPU hardware state:

- `PA_SC`, `PA_SU`, and `PA_CL` fields control rasterization, viewport/scissor transforms, clipping, culling, point/line behavior, screen/grid distribution, and primitive filtering.
- `SPI` fields control pixel shader input routing, interpolation mode selection, barycentric inputs, vertex shader export count, temporary ring sizing, and shader export formats.
- `CB`, `SX`, and `DB` fields control color export masks, DCC behavior, blend constants, MRT blend rules, color control, depth/stencil tests, EQAA, and shader depth/export behavior.
- `VGT` fields control draw initiation, DMA base/index payloads, event addresses, tessellation controls, output paths, and primitive grouping.
- `CP_*` fields expose context identifiers and performance-monitor enable state.

Because all data is compile-time macro data, local memory corruption is not a failure mode. The primary failure mode is silent hardware misprogramming in consumers if a mask, shift, or macro name is wrong.

## Dependencies

- Direct include users visible in this tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/soc15.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v1_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/gmc_v9_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_ai.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v9.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_arcturus.c`, `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager_v9.c`, and `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_inc.h`.
- The matching address header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_offset.h`. It supplies register offsets and base-index macros; this chunk supplies only field layouts.
- The constants depend on common AMDGPU field helper macros that expect exact `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` names.
- The data is ASIC-generation-specific. Similar field names appear in older GCA/GFX 8 headers and newer GC headers, but GC 9.0 values must be treated as their own hardware contract.

## Risks And Invariants

- Numeric fidelity is the central invariant. A one-bit error in a shift or mask can make a driver set, clear, or preserve the wrong hardware field while still compiling cleanly.
- Macro spelling is API surface. Token-pasting consumers and generated register tables can break if any `REGISTER__FIELD` spelling changes.
- Repeated instance families must stay aligned. Copy/paste drift across `SPI_PS_INPUT_CNTL_0..31`, `PA_SC_VPORT_SCISSOR_0..15`, viewport transform registers, `SX_MRT0..7`, `CB_BLEND0..7`, or `CB_MRT0..7` would be difficult to catch at compile time and could affect only one render target, input, or viewport.
- Some fields are full-width payloads rather than narrow flags, for example blend constants, viewport Z min/max, clip-plane coefficients, DMA immediate data, event address payloads, and tessellation min/max values.
- Several dense state registers mix independent feature bits and multi-bit enumerations, including `DB_DEPTH_CONTROL`, `DB_SHADER_CONTROL`, `PA_CL_CLIP_CNTL`, `PA_SU_SC_MODE_CNTL`, `PA_CL_VS_OUT_CNTL`, `CB_BLEND*_CONTROL`, `SX_BLEND_OPT_CONTROL`, and `SPI_PS_INPUT_CNTL_*`. Consumers must preserve reserved bits and unrelated fields when updating one field.
- The slice starts and ends in the middle of register definitions, so chunk-local validation must account for missing fields just outside the requested line range.
- This header has generated-register-data characteristics. Manual edits risk diverging from AMD's authoritative register database and from the matching offset header.

## Unresolved Cross-Chunk References

- Lines before this chunk contain the `CB_SHADER_MASK` heading and `OUTPUT0_ENABLE`/`OUTPUT1_ENABLE` shift definitions. This chunk starts at `CB_SHADER_MASK__OUTPUT2_ENABLE__SHIFT` on line 14712.
- Lines after this chunk complete `VGT_GROUP_PRIM_TYPE` by adding `RETAIN_ORDER`, `RETAIN_QUADS`, and `PRIM_ORDER` masks, then continue into `VGT_GROUP_FIRST_DECR` and later primitive grouping vector controls.
- The full file include guard, copyright header, earlier GC 9.0 register-field groups, later register-field groups, and closing `#endif` are outside this chunk.
- Absolute MMIO addresses and base-index metadata are outside this file in `gc_9_0_offset.h`; this chunk alone cannot identify the address of any register.
- Actual programming paths for viewport state, blend/depth/stencil state, SPI input setup, draw initiation, clipping, and primitive/tessellation control are in GC 9.0 driver source files and generated state tables outside this chunk.
