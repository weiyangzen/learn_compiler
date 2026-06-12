# Chunk Research: chunk_eaf71d3a8543_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h`
Line range: 19882-22331

## Scope

This chunk is a mid-file slice of the generated GFX11 `gc_11_0_0_sh_mask.h` register field header. It contains 2,165 visible `#define` entries grouped under 285 register comments. The content is data-only C preprocessor API: each register field has a `__SHIFT` constant and a matching `_MASK` constant, with no functions, structs, enums, include directives, or executable statements.

The range starts inside the `PA_SC_VPORT_SCISSOR_9_BR` group and ends inside `PA_SU_OVER_RASTERIZATION_CNTL`. Complete visible groups cover viewport scissors 10-15, viewport depth bounds 0-15, rasterizer/tile steering/VRS state, command processor context identifiers, CB/DB blend, stencil and depth controls, clipper viewport transforms and user clip planes, SPI pixel-shader interpolation/export controls, SX blend optimization, VGT draw control, and PA clip/setup/rasterization controls.

## APIs And Data Defined

- The exported API is a large set of macros named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- Single-field data registers use full-width masks, for example `PA_SC_VPORT_ZMIN_n__VPORT_ZMIN_MASK`, `PA_CL_VPORT_*__VPORT_*_MASK`, `PA_CL_UCP_*__DATA_REGISTER_MASK`, `CB_BLEND_*__BLEND_*_MASK`, `VGT_MULTI_PRIM_IB_RESET_INDX__RESET_INDX_MASK`, and scratch/base/data registers.
- Viewport scissor groups define 15-bit coordinate fields: top-left groups include `TL_X`, `TL_Y`, and `WINDOW_OFFSET_DISABLE`; bottom-right groups include `BR_X` and `BR_Y`.
- Raster and screen-control groups define routing and geometry fields such as `PA_SC_RASTER_CONFIG`, `PA_SC_RASTER_CONFIG_1`, `PA_SC_SCREEN_EXTENT_CONTROL`, `PA_SC_TILE_STEERING_OVERRIDE`, and `PA_RATE_CNTL`.
- VRS groups define override, feedback surface, base address extension, size, and cache-policy fields: `PA_SC_VRS_OVERRIDE_CNTL`, `PA_SC_VRS_RATE_FEEDBACK_*`, `PA_SC_VRS_RATE_CACHE_CNTL`, and `PA_SC_VRS_RATE_*`.
- Color/depth backend groups define cache, blending, stencil, depth, EQAA, shader depth behavior, and color write state: `CB_RMI_GL2_CACHE_CONTROL`, `CB_FDCC_CONTROL`, `CB_COVERAGE_OUT_CONTROL`, `DB_STENCIL_CONTROL`, `DB_STENCILREFMASK`, `DB_DEPTH_CONTROL`, `DB_EQAA`, `CB_COLOR_CONTROL`, and `DB_SHADER_CONTROL`.
- Clipper groups define 16 viewport transform slots with X/Y/Z scale and offset registers, six user clip planes with X/Y/Z/W components, programmable near-clip Z, point size/radius registers, `PA_CL_CLIP_CNTL`, `PA_CL_VTE_CNTL`, `PA_CL_VS_OUT_CNTL`, `PA_CL_NANINF_CNTL`, and `PA_CL_NGG_CNTL`.
- SPI groups define 32 `SPI_PS_INPUT_CNTL_n` attribute-control registers plus aggregate interpolation/export state such as `SPI_VS_OUT_CONFIG`, `SPI_PS_INPUT_ENA`, `SPI_PS_INPUT_ADDR`, `SPI_INTERP_CONTROL_0`, `SPI_PS_IN_CONTROL`, `SPI_BARYC_CNTL`, scratch base registers, and shader export format registers.
- SX and CB blend groups define per-MRT downconvert, optimization, epsilon, blend-operation, and blend-control fields for MRT0-MRT7.
- VGT and GE groups define draw initiator, DMA base, event address, and max output per subgroup fields.

## Control Flow

There is no runtime control flow in this chunk. All entries are compile-time constants.

The consuming flow is indirect:

1. GFX11/KFD/display source includes `gc/gc_11_0_0_sh_mask.h` with the matching offset headers.
2. Register programming code builds a 32-bit register value by shifting a field value by `<REGISTER>__<FIELD>__SHIFT` and masking it with `<REGISTER>__<FIELD>_MASK`.
3. The value is written through MMIO or packet/register update helpers using register offsets from companion generated headers.

Incorrect values here therefore alter later control flow only by causing consumers to set, clear, or test the wrong hardware bitfields.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants describe hardware state layout for GFX11 graphics registers. Consumers use them to encode state for viewport clipping/scissoring, depth and stencil tests, VRS, interpolation, shader exports, color blending, rasterizer setup, primitive filtering, NGG reuse behavior, and draw initiator fields.
- Repeated instance groups are an important state model: viewports 0-15, user clip planes 0-5, pixel-shader inputs 0-31, MRTs 0-7, and blend controls 0-7 share field layouts but expose distinct macro names.
- The `SPI_PS_INPUT_CNTL_n` layout changes after input 19: entries 0-19 include point-sprite texture fields, while 20-31 omit `PT_SPRITE_TEX` and `PT_SPRITE_TEX_ATTR1`. Consumers must not assume every input-control register has the exact same visible fields.
- Mask constants include the `L` suffix and are intended as 32-bit register masks. They should be treated as generated numeric constants, not as typed abstractions.

## Dependencies

- Direct include consumers found in this tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v11_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v11.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/mes_v11_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/imu_v11_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v6_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v3_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/soc21.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_display.c`, KFD queue/MQD management files, and `sources/linux/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_plane.c`.
- Companion offset/address definitions are outside this chunk, especially `gc_11_0_0_offset.h` and related generated GC/GFX11 register headers.
- Register write/read helpers and packet builders are outside this header. This chunk only supplies field encodings; it does not identify register addresses or perform IO.
- The file-level include guard and license are outside this range, so this chunk is not a standalone header.
- Semantics for enum-like field values, such as blend functions, compare functions, export formats, cache policies, VRS rates, and raster modes, must come from hardware documentation or consuming code; this chunk only gives bit positions.

## Risks And Invariants

- The main invariant is generated-register fidelity. A one-bit shift or mask change can silently program a different hardware field while still compiling.
- Macro names are part of the API. Token-pasting and hand-written register code depend on exact register and field spelling.
- Shift/mask pairs must remain synchronized. For example, a field shifted to bit `0x10` should have a mask covering the corresponding high bits; changing only one side is hazardous.
- Repeated blocks invite copy/paste mistakes. Viewport, MRT, blend, and `SPI_PS_INPUT_CNTL_n` groups must preserve their numeric suffixes and field differences.
- Boundary chunks are incomplete: this slice starts after the first `PA_SC_VPORT_SCISSOR_9_BR__BR_X__SHIFT` line and ends before the rest of `PA_SU_OVER_RASTERIZATION_CNTL`.
- Full-width `0xFFFFFFFFL` masks are intentional for data payload registers and should not be narrowed by generic cleanup.
- Adjacent ASIC generations have similar but not identical field layouts. Backporting or comparing against older `gfx_8_*_sh_mask.h` style headers can mislead because GFX11 adds or removes fields such as GFX11-specific VRS and shader-control bits.

## Unresolved Cross-Chunk References

- Lines before 19882 contain the opening of `PA_SC_VPORT_SCISSOR_9_BR` and all earlier scissor/top-left groups; line 19882 begins with `BR_Y__SHIFT`, so the complete group must be merged with the previous chunk.
- Lines after 22331 contain the remaining `PA_SU_OVER_RASTERIZATION_CNTL` fields and masks, followed by later PA/SPI/DB/CB register groups and the eventual closing include guard.
- Register offsets, base indexes, and absolute MMIO addresses are unresolved from this chunk alone.
- Field value meanings are unresolved for enum-like fields such as blend factors/functions, compare functions, export formats, VRS rates, point-sprite overrides, and raster/primitive modes.
- Runtime safety depends on consumers in GFX11, KFD, display, SDMA, and GFXHUB code paths that are outside the requested range.
