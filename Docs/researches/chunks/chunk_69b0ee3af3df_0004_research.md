# Chunk Research: chunk_69b0ee3af3df_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h`
Line range: 7292-9802

## Scope

This chunk is a generated-style slice of the AMD GC 9.4.2 shader/register mask header. It contains preprocessor constants only: field shift macros named `<REGISTER>__<FIELD>__SHIFT` and field mask macros named `<REGISTER>__<FIELD>_MASK`.

The range contains 2,151 `#define` entries across 358 visible register comment sections. There are no functions, structs, enums, variables, include directives, conditionals, or executable statements in this range.

The chunk starts in the tail of the `GDS_OA_VMID9` field definitions, completes `GDS_OA_VMID10` through `GDS_OA_VMID15`, covers GDS/GWS reset and context-switch counter masks, then enters `addressBlock: gc_gfxdec0`. Most of the chunk describes depth buffer, scan converter, viewport, color buffer, clipping, primitive, and shader processor interpolation/input-control field layouts. It ends at the first `SPI_TMPRING_SIZE` field shift.

## APIs And Data Defined

The exported API is a large macro namespace consumed by AMDGPU code that builds register values for GC 9.4.2 hardware. Each register field normally has a pair:

- `<REGISTER>__<FIELD>__SHIFT`: the bit position used when packing or extracting the field.
- `<REGISTER>__<FIELD>_MASK`: the bit mask for the field in a 32-bit register value.

Major visible groups:

- `GDS_OA_VMID9` tail and `GDS_OA_VMID10` through `GDS_OA_VMID15`: per-VMID ordered-append mask fields with low 16-bit `MASK` and high 16-bit `UNUSED` masks.
- `GDS_GWS_RESET0` and `GDS_GWS_RESET1`: one-bit reset fields for global wave sync resources 0-31 and 32-63, respectively.
- `GDS_GWS_RESOURCE_RESET`: scalar reset command layout with `RESET` at bit 0 and `RESOURCE_ID` in bits 8-15.
- `GDS_COMPUTE_MAX_WAVE_ID`: 12-bit maximum wave-id field.
- `GDS_OA_RESET_MASK` and `GDS_OA_RESET`: reset selection/action fields for ME0 graphics/compute engines and ME1 pipe0-pipe3.
- `GDS_ENHANCE`, `GDS_OA_CGPG_RESTORE`, `GDS_CS_CTXSW_STATUS`, and `GDS_GFX_CTXSW_STATUS`: GDS enhancement, clock/power restore, and context-switch status bitfields.
- Repeated GDS context-switch counters: `GDS_CS_CTXSW_CNT0-3`, `GDS_VS_CTXSW_CNT0-3`, `GDS_GS_CTXSW_CNT0-3`, and `GDS_PS0_CTXSW_CNT0-3` through `GDS_PS7_CTXSW_CNT0-3`, each exposing 32-bit counter masks.
- `addressBlock: gc_gfxdec0` begins at line 7762 and defines graphics pipeline field layouts.
- DB/depth-buffer state: `DB_RENDER_CONTROL`, `DB_COUNT_CONTROL`, `DB_DEPTH_VIEW`, `DB_RENDER_OVERRIDE`, `DB_RENDER_OVERRIDE2`, HTILE bases, depth/stencil read/write bases, `DB_DFSM_CONTROL`, `DB_Z_INFO`, `DB_Z_INFO2`, `DB_STENCIL_INFO`, `DB_STENCIL_INFO2`, depth/stencil clear, bounds, size, and stencil operation/reference masks.
- PA/SC raster and scissor state: screen/window/generic/viewport scissor registers, clip rectangles 0-3, edge rule, hardware screen offset, viewport Z min/max 0-15, raster config, raster config 1, screen extent, tile steering override, vertical/horizontal grid registers, and viewport scale/offset registers 0-15.
- CB/color-buffer state: target and shader masks, blend constants, and DCC control fields.
- CP context identity/perf registers: `CP_PERFMON_CNTX_CNTL`, `CP_PIPEID`, `CP_RINGID`, and `CP_VMID`.
- VGT primitive reset index: full 32-bit `RESET_INDX`.
- PA/CL clip state: user clip plane components `PA_CL_UCP_0_X` through `PA_CL_UCP_5_W` and `PA_CL_PROG_NEAR_CLIP_Z`.
- SPI shader-input state: `SPI_PS_INPUT_CNTL_0` through `SPI_PS_INPUT_CNTL_31`, `SPI_VS_OUT_CONFIG`, `SPI_PS_INPUT_ENA`, `SPI_PS_INPUT_ADDR`, `SPI_INTERP_CONTROL_0`, `SPI_PS_IN_CONTROL`, `SPI_BARYC_CNTL`, and the start of `SPI_TMPRING_SIZE`.

The `SPI_PS_INPUT_CNTL_n` blocks are repetitive but not completely identical. Entries 0-19 expose additional `CYL_WRAP`, `PT_SPRITE_TEX`, and `PT_SPRITE_TEX_ATTR1` fields. Entries 20-31 omit those fields and retain the common offset/default/flat-shade/duplicate/FP16/default-attr/valid-bit layout.

## Control Flow

There is no runtime control flow in this chunk. The preprocessor does not branch in this range.

The only control-like structure is generated ordering:

1. Finish per-VMID GDS ordered-append masks.
2. Define GDS/GWS reset, status, enhancement, restore, and context-switch counter fields.
3. Switch to `gc_gfxdec0` graphics decode register fields.
4. Define DB, PA/SC, CB, CP, VGT, PA/CL, and SPI field layouts in hardware register-map order.
5. Stop after the first `SPI_TMPRING_SIZE` shift macro, leaving the rest of that register for the next chunk.

Runtime sequencing, polling, locking, and register programming decisions live in consumers that include this header with the matching offset header and register access helpers.

## State And Data Effects

This chunk has no direct state effects. It does not allocate memory, read hardware registers, write hardware registers, mutate driver objects, or synchronize with locks.

The macros indirectly affect hardware state when included code uses them to pack or mask MMIO register values. Errors in this chunk would alter:

- GDS ordered append and GWS resource reset behavior, including per-resource reset targeting.
- Context-switch status/counter interpretation for compute, graphics, vertex, geometry, and pixel shader paths.
- Depth/stencil buffer control, compression, clear, read/write base, bounds, format, and override behavior.
- Scissor, viewport, rasterization mapping, tile steering, clip rectangle, edge rule, screen offset, and viewport transform state.
- Color-buffer write masks, shader masks, blend constants, and DCC compression-control behavior.
- Command processor identity/performance context field extraction.
- Shader input interpolation, default values, point-sprite/cylindrical-wrap attributes, pixel shader input enables/addresses, barycentric control, and vertex shader export count.

The state invariant is that every shift and mask must match the GC 9.4.2 hardware register database and must stay synchronized with the companion register offset header.

## Dependencies

Visible and inferred dependencies:

- The file-level include guard and license are outside this chunk but enclose these macros in `_gc_9_4_2_SH_MASK_HEADER`.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_offset.h` is the expected companion offset header. Offset macros identify where a register lives; this chunk defines how to pack and unpack fields inside the register.
- Direct include users found in the AMD GPU subtree include `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_4_2.c` and `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_aldebaran.c`.
- AMD register helper macros and functions in the wider driver typically combine these `__SHIFT`/`_MASK` constants with read/modify/write operations. Those helpers are not defined in this chunk.
- Similar macro names exist in other ASIC-family mask headers, such as older `gca/gfx_*_sh_mask.h` and newer `gc/gc_10_3_0_sh_mask.h`, but those are parallel hardware definitions rather than dependencies of this chunk.
- The authoritative source for the numeric values is the external AMD hardware register database or generated header pipeline; this file does not include provenance metadata for individual fields.

## Risks And Invariants

- Boundary risk: line 7292 begins with `GDS_OA_VMID9__MASK_MASK` and `GDS_OA_VMID9__UNUSED_MASK`; the matching `GDS_OA_VMID9` section comment and `__SHIFT` definitions are immediately before this chunk.
- Boundary risk: line 9802 defines only `SPI_TMPRING_SIZE__WAVES__SHIFT`; its remaining shift and mask macros continue after this chunk.
- Macro-pair invariant: each complete field should have both a shift and mask definition. Most complete sections in this range follow that pattern, but chunk boundaries intentionally split `GDS_OA_VMID9` and `SPI_TMPRING_SIZE`.
- Repetition risk: many blocks differ only by numeric suffixes, especially `GDS_PS{0..7}_CTXSW_CNT{0..3}`, viewport/scissor registers 0-15, clip-plane components, and `SPI_PS_INPUT_CNTL_0-31`. Generated or manual copy errors can be hard to see because most values follow regular bit-position patterns.
- Register-family risk: the macros are globally visible after inclusion. Including incompatible ASIC-family shift/mask headers in the same translation unit can produce redefinition conflicts or hide that code is using field definitions for the wrong hardware generation.
- Hardware-programming risk: wrong DB, PA/SC, CB, or SPI masks can cause writes to reserved bits or incorrect field packing. Effects could include broken depth/stencil tests, invalid compression behavior, wrong viewport/scissor clipping, bad render-backend mapping, missing color writes, or incorrect shader interpolation.
- GDS/GWS risk: reset and resource-id fields are low-level controls. Incorrect masks could reset the wrong resource or fail to reset a resource, which may affect compute/graphics synchronization.
- Synchronization risk: these mask definitions must agree with `gc_9_4_2_offset.h`, packet/register access code, and any tables that select GC 9.4.2 registers. A correct mask applied to the wrong offset is still a hardware programming bug.
- Reserved/unused field risk: fields named `UNUSED` appear in the GDS OA VMID masks. Consumers should preserve reserved bits according to hardware requirements; this chunk does not state whether unused bits must be written as zero, preserved, or ignored.

## Unresolved Cross-Chunk References

- The beginning of the `GDS_OA_VMID9` section is before line 7292; this chunk sees only the mask macros for that register.
- Earlier chunks contain the file prologue, include guard opening, prior address blocks, and the `GDS_OA_VMID0-8` definitions that establish the repeated per-VMID pattern.
- Later chunks contain the rest of `SPI_TMPRING_SIZE`, subsequent SPI/SQ/TA/TCP/TCC or other GC register blocks, and the final `#endif`.
- Register offsets for every field in this chunk are outside this file and must be resolved from the matching GC 9.4.2 offset header.
- Runtime behavior for these fields is unresolved from this header alone; it depends on consumer code paths in AMDGPU/KFD and on hardware documentation for legal values, write-one-to-clear behavior, reset sequencing, polling requirements, and reserved-bit handling.
