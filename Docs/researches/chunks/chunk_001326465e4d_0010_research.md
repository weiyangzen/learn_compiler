# Chunk Research: chunk_001326465e4d_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h`
Line range: 22218-24666

## Scope

This chunk is a middle slice of the generated GC 11.0.3 shader/register bitfield mask header. It contains C preprocessor constants only: no functions, structs, enums, inline helpers, executable statements, or include-guard boundaries are visible in this range.

The range defines 2,165 `#define` entries for bit positions and masks. The naming convention is consistent with AMD generated register headers: `REGISTER__FIELD__SHIFT` gives the low bit position, and `REGISTER__FIELD_MASK` gives the packed bit mask for that field. Consumers pair these definitions with matching register address constants from `gc_11_0_3_offset.h`.

## APIs And Data Defined

The chunk exports compile-time field metadata for a large group of graphics pipeline registers:

- Viewport/scissor and depth range fields: the slice starts inside `PA_SC_VPORT_SCISSOR_10_TL` and continues through scissor registers 10-15, viewport Z min/max registers 0-15, 16 sets of viewport scale/offset registers, point radius/size/cull radius registers, and user clip planes `PA_CL_UCP_0_*` through `PA_CL_UCP_5_*`.
- Rasterization, screen, and primitive assembly fields: `PA_SC_RASTER_CONFIG`, `PA_SC_RASTER_CONFIG_1`, `PA_SC_SCREEN_EXTENT_CONTROL`, `PA_SC_TILE_STEERING_OVERRIDE`, `PA_RATE_CNTL`, `VGT_MULTI_PRIM_IB_RESET_INDX`, `VGT_DMA_BASE*`, `VGT_DRAW_INITIATOR`, `VGT_EVENT_ADDRESS_REG`, `GE_MAX_OUTPUT_PER_SUBGROUP`, `PA_SU_SC_MODE_CNTL`, line stipple registers, primitive filter registers, small primitive filter control, `PA_CL_NGG_CNTL`, and the first shift entries for `PA_SU_OVER_RASTERIZATION_CNTL`.
- Context and command processor fields: `CP_PERFMON_CNTX_CNTL`, `CP_PIPEID`, `CP_RINGID`, `CP_VMID`, and `CONTEXT_RESERVED_REG0/1`.
- Variable-rate shading and rate feedback fields: `PA_SC_VRS_OVERRIDE_CNTL`, `PA_SC_VRS_RATE_FEEDBACK_BASE`, `PA_SC_VRS_RATE_FEEDBACK_BASE_EXT`, `PA_SC_VRS_RATE_FEEDBACK_SIZE_XY`, `PA_SC_VRS_RATE_CACHE_CNTL`, `PA_SC_VRS_RATE_BASE`, `PA_SC_VRS_RATE_BASE_EXT`, and `PA_SC_VRS_RATE_SIZE_XY`.
- Color, blend, depth, and stencil fields: `CB_RMI_GL2_CACHE_CONTROL`, blend constants `CB_BLEND_RED/GREEN/BLUE/ALPHA`, `CB_FDCC_CONTROL`, `CB_COVERAGE_OUT_CONTROL`, `DB_STENCIL_CONTROL`, front/back stencil ref/mask pairs, `SX_PS_DOWNCONVERT_CONTROL`, `SX_PS_DOWNCONVERT`, `SX_BLEND_OPT_EPSILON`, `SX_BLEND_OPT_CONTROL`, `SX_MRT0_BLEND_OPT` through `SX_MRT7_BLEND_OPT`, `CB_BLEND0_CONTROL` through `CB_BLEND7_CONTROL`, `DB_DEPTH_CONTROL`, `DB_EQAA`, `CB_COLOR_CONTROL`, and `DB_SHADER_CONTROL`.
- Shader input and interpolation fields: `SPI_PS_INPUT_CNTL_0` through `SPI_PS_INPUT_CNTL_31`, `SPI_VS_OUT_CONFIG`, `SPI_PS_INPUT_ENA`, `SPI_PS_INPUT_ADDR`, `SPI_INTERP_CONTROL_0`, `SPI_PS_IN_CONTROL`, `SPI_BARYC_CNTL`, temporary ring size, scratch base low/high, and shader index/position/Z/color format registers.
- Clip and vertex transform fields: `PA_CL_CLIP_CNTL`, `PA_CL_VTE_CNTL`, `PA_CL_VS_OUT_CNTL`, and `PA_CL_NANINF_CNTL`.

Several families are intentionally repeated by instance number. Examples include 16 viewport Z ranges, 16 viewport transform register sets, 32 pixel shader input controls, 8 MRT blend optimization blocks, and 8 color blend control blocks. The repeated layouts are part of the macro API because driver code and generated register tables often rely on exact instance suffixes.

## Control Flow

There is no runtime control flow in this chunk. The visible macros affect control flow indirectly by allowing driver code to assemble register values and decode register state with standard bitfield helpers.

Typical consuming flow:

1. GC 11.0.3 implementation files include `gc_11_0_3_offset.h` for register addresses and `gc_11_0_3_sh_mask.h` for field masks/shifts.
2. Code builds values with helper macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, or equivalent mask/shift expressions.
3. The resulting values are written to MMIO registers or read back from hardware state.

Within this range, the visible constants primarily describe graphics state programming rather than scheduling logic: viewport/scissor setup, raster configuration, VRS setup, pixel shader input routing, interpolation, blend state, depth/stencil state, clipping, vertex transform behavior, primitive filtering, and NGG vertex reuse fields.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants describe bit layouts for state that is mutable in the GPU hardware:

- PA/SC/CL/SU registers control rasterization, viewport/scissor transforms, clipping, primitive filtering, line stipple, over-rasterization, and NGG-facing setup state.
- SPI registers control shader input enable/address masks, pixel shader interpolation, barycentric selection, scratch and temporary ring sizing, and shader output format interpretation.
- CB/SX/DB registers control color blending, downconversion, compression/cache behavior, coverage output, stencil, depth, EQAA, and shader-driven depth/export behavior.
- CP context registers identify current pipe, ring, VMID, performance counter context, and reserved context storage.
- VRS registers control override modes, rate image base/size, feedback base/size, and rate-cache behavior.

Because all data is compile-time macro data, errors do not create local memory corruption in this file. The failure mode is hardware state misprogramming in consumers: a wrong bit position or mask can cause the driver to preserve, clear, or set the wrong hardware field.

## Dependencies

- Direct GC 11.0.3 C consumers found in this tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v11_0_3.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/imu_v11_0_3.c`, and `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v3_0_3.c`; each includes both `gc/gc_11_0_3_offset.h` and `gc/gc_11_0_3_sh_mask.h`.
- The matching offset header, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_offset.h`, supplies the `mm...` register-address constants. This chunk only supplies field shifts and masks.
- Register access depends on common AMDGPU register helpers and token-pasting field helpers that expect exact macro names with `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` forms.
- The constants are generated ASIC contract data. Similar register families appear in other GC generations such as `gc_10_1_0_sh_mask.h`, `gc_11_0_0_sh_mask.h`, `gc_11_5_0_sh_mask.h`, and `gc_12_*_sh_mask.h`, but the GC 11.0.3 values must be treated as their own hardware-specific map.

## Risks And Invariants

- Exact numeric fidelity is the main invariant. A single wrong mask or shift can silently program an unrelated field in a hardware register.
- Macro spelling is an API. Token-pasting consumers and generated register lists can fail to compile if a register or field macro is renamed even when the value is unchanged.
- Repeated instance blocks must remain aligned. `SPI_PS_INPUT_CNTL_0` through `31`, `CB_BLEND0_CONTROL` through `7`, and viewport registers must keep their instance suffixes and matching field layout; a copy/paste error across instances would compile but affect the wrong shader input, target, or viewport.
- Some masks cover full 32-bit values, for example viewport Z and many scalar register payload fields. Consumers must not assume every field is a narrow bitfield.
- The slice starts and ends mid-register-group. Chunk-local completeness checks must account for missing lines just outside the requested range.
- This file is generated-style data. Manual edits risk diverging from the authoritative hardware register database and from the matching offset header.

## Unresolved Cross-Chunk References

- Lines before this chunk contain the `PA_SC_VPORT_SCISSOR_10_TL` heading and its `TL_X` and `TL_Y` shift definitions at lines 22215-22217. This chunk starts at the remaining shift and mask entries for the same register.
- Lines after this chunk complete `PA_SU_OVER_RASTERIZATION_CNTL`, adding `DISCARD_0_AREA_RECTANGLES`, `USE_PROVOKING_ZW`, and all visible masks for that register at lines 24667-24673, then continue into `PA_STEREO_CNTL`.
- The full header's include guard, earlier GC register field groups, later field groups, and closing `#endif` are outside this chunk.
- The matching register offsets and any base-index information are outside this file in `gc_11_0_3_offset.h`; absolute MMIO addresses cannot be derived from this chunk alone.
- The actual programming paths for viewport, blend, VRS, SPI input, depth/stencil, and primitive setup state are outside this chunk. The three GC 11.0.3 C files include the header, but the specific graphics-state macros in this range are not directly referenced by name in the limited consumer search performed for this chunk.
