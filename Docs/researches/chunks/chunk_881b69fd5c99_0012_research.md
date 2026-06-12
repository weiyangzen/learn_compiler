# Chunk Research: chunk_881b69fd5c99_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_sh_mask.h`
Line range: 27691-30189

## Scope

This chunk is a generated-style slice of the AMD GC 12.0.0 shader/register shift-mask header. It contains C preprocessor constants only: `__SHIFT` bit positions and `_MASK` bit masks for individual fields in 32-bit graphics-core registers. There are no functions, structs, enums, conditionals, includes, executable statements, or file-level guards in this range.

The requested range contains 2,153 `#define` lines: 1,075 shift macros and 1,078 mask macros. The small mismatch is caused by chunk boundaries. The chunk starts inside the tail of `DB_SHADER_CONTROL`, where only the final mask definitions are visible, and it ends at the first `PA_CL_CLIP_CNTL` shift definition, with the rest of that register outside the range.

Most complete content in this chunk covers depth/stencil state, scissor and viewport state, raster configuration, variable-rate shading state, viewport transform and clip-plane constants, pixel shader interpolation/input export controls, PS input mapping slots, SX color/blend optimization registers, CB blend controls, point-size registers, and the first line of clip-control state.

## APIs And Data Defined

The exported API is macro-only. Consumers include this header and use symbols with these forms:

- `<REGISTER>__<FIELD>__SHIFT`: right-shift amount for a field within a register.
- `<REGISTER>__<FIELD>_MASK`: bit mask selecting that field in a register value.

Consumers pair these constants with the matching GC 12.0.0 register offset header and AMDGPU register helper macros to build, update, or decode MMIO register values.

Major visible register families:

- Partial depth-buffer shader control tail: final `DB_SHADER_CONTROL` masks for pre-shader depth coverage, OREO blend, and intrinsic-rate override fields are present without their matching shifts.
- Depth/stencil and antialiasing state: `DB_DEPTH_CONTROL`, `DB_STENCIL_CONTROL`, `DB_EQAA`, `DB_ALPHA_TO_MASK`, stencil reference/op/read/write mask registers, and BC base address low/high registers.
- Memory policy knobs for scan/depth metadata paths: `SC_MEM_TEMPORAL` and `SC_MEM_SPEC_READ` define VRS, HiZ, and HiS temporal/speculative read/write policy fields.
- Viewport and scissor rectangles: `PA_SC_VPORT_0_TL/BR` through `PA_SC_VPORT_15_TL/BR`, screen/window/generic scissor TL/BR registers, cliprect TL/BR registers 0-3, viewport scissor TL/BR registers 0-15, and cliprect extension registers 0-3.
- User clip plane constants: `PA_CL_UCP_0_X/Y/Z/W` through `PA_CL_UCP_5_X/Y/Z/W` are full-width data-register macros, followed by `PA_CL_PROG_NEAR_CLIP_Z`.
- Raster and screen mapping controls: `PA_RATE_CNTL`, `PA_SC_RASTER_CONFIG`, `PA_SC_RASTER_CONFIG_1`, `PA_SC_SCREEN_EXTENT_CONTROL`, `PA_SC_TILE_STEERING_OVERRIDE`, `PA_SC_EDGERULE`, `PA_SU_HARDWARE_SCREEN_OFFSET`, `CB_CP_PIPEID`, and `CB_CP_VMID`.
- Variable-rate shading and rate feedback: `PA_SC_VRS_OVERRIDE_CNTL`, VRS rate feedback base/ext/size, `PA_SC_VRS_INFO`, VRS rate base/ext/size, and related surface/writeback controls.
- Color-buffer and viewport transform data: `CB_RMI_GL2_CACHE_CONTROL`, blend color channels, guard-band clip/discard adjustments, and viewport scale/offset/Z min/Z max registers for viewports 0-15.
- Pixel shader interpolation and export formats: `SPI_PS_IN_CONTROL`, `SPI_INTERP_CONTROL_0`, `SPI_SHADER_IDX_FORMAT`, `SPI_SHADER_POS_FORMAT`, `SPI_SHADER_Z_FORMAT`, `SPI_SHADER_COL_FORMAT`, `SPI_BARYC_CNTL`, `SPI_PS_INPUT_ENA`, and `SPI_PS_INPUT_ADDR`.
- Pixel shader input routing: `SPI_PS_INPUT_CNTL_0` through `SPI_PS_INPUT_CNTL_31` define offset, flat-shade control, default value, cylinder-wrap, attribute index, component packing, field extension, and primitive-attribute flags. The later slots omit the `FLAT_SHADE` field visible in the earlier slots, so consumers should not assume every slot has identical field count.
- SPI/SX scratch, downconvert, and blend optimization: `SPI_BARYC_SSAA_CNTL`, `SPI_TMPRING_SIZE`, graphics scratch base low/high, `SX_PS_DOWNCONVERT_CONTROL`, `SX_PS_DOWNCONVERT`, `SX_BLEND_OPT_EPSILON`, `SX_BLEND_OPT_CONTROL`, and `SX_MRT0_BLEND_OPT` through `SX_MRT7_BLEND_OPT`.
- Color blend controls: `CB_BLEND0_CONTROL` through `CB_BLEND7_CONTROL` define source/destination blend factors, color/alpha combine functions, separate alpha blend, enable, and ROP3 disable bits for each MRT.
- Tail registers: `PA_CL_POINT_X_RAD`, `PA_CL_POINT_Y_RAD`, `PA_CL_POINT_SIZE`, `PA_CL_POINT_CULL_RAD`, `GE_MAX_OUTPUT_PER_SUBGROUP`, and the first `PA_CL_CLIP_CNTL__UCP_ENA_0__SHIFT` line.

Common field patterns include low/high halfword coordinate packing (`*_X` at shift `0x0`, `*_Y` at shift `0x10`), full-width payload masks (`0xFFFFFFFFL`), repeated per-viewport and per-MRT families, one-bit enable/status/control flags, and compact enum fields with 2-, 3-, 4-, 5-, or 8-bit masks.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is the generated register-map order: depth/stencil fields, scan/raster viewport/scissor fields, clip-plane and viewport transform fields, SPI pixel-shader setup, SX blend optimization, CB blend controls, point-size state, and then the start of clip-control state.

Runtime control flow is implemented by consumers outside this header. A typical consuming path includes the matching offset and mask headers, builds a register value by shifting a requested field value by a `__SHIFT` macro, constrains or selects bits with the matching `_MASK`, and then reads or writes hardware registers through AMDGPU MMIO helpers or generated register-update wrappers.

Because this chunk has no preprocessor branching, it cannot choose behavior by ASIC stepping, feature flag, pipe count, render-backend topology, or shader mode. Those decisions are made by the driver code that selects which registers to program and which field values are legal.

## State And Data Effects

This chunk has no direct state effects. It does not allocate memory, declare storage, acquire locks, access MMIO, submit commands, or mutate driver data structures.

The macros affect hardware state indirectly when used by driver code:

- Depth/stencil macros control Z/stencil enablement, depth writes, stencil operations, front/back stencil compare functions, EQAA sample behavior, alpha-to-mask behavior, and stencil reference/mask values.
- Viewport/scissor/clip macros affect rasterization bounds, window and screen clipping, cliprect inclusion rules, edge rules, hardware screen offsets, viewport scissors, user clip planes, near clip Z, and viewport transform scale/offset/Z bounds.
- Raster configuration and tile-steering macros affect mapping among shader engines, scan converters, packers, render backends, VMID/pipe identification, and screen extent behavior.
- VRS and memory policy macros affect rate image/feedback base addresses, dimensions, override rate selection, feedback writeback, and temporal/speculative behavior for VRS, HiZ, and HiS metadata paths.
- SPI pixel-shader macros affect interpolation modes, point-sprite override components, pixel shader wave width, export formats, barycentric controls, PS input enables, PS input addresses, and per-input attribute mapping.
- SX and CB macros affect render-target downconversion, blend optimization disable/epsilon settings, per-MRT blend optimization equations, and actual per-MRT color/alpha blend state.
- Scratch and temporary-ring macros expose full-width scratch base and temp-ring size programming surfaces for graphics shader operation.

Correctness depends on consumers preserving unrelated bits on partial-field updates, programming repeated register instances with the intended index, and respecting hardware sequencing rules that are not represented in this generated header.

## Dependencies

Visible and inferred dependencies:

- The matching offset header, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_offset.h`, supplies MMIO register offsets and base indexes. This chunk supplies only field positions and masks.
- Known local includers of this GC 12.0.0 mask header include `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v12_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v12.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/soc24.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/mes_v12_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v7_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/imu_v12_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v12_0.c`, `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager_v12.c`, and `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager_v12.c`.
- AMDGPU register access helpers and generated token-pasting macros depend on the exact `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` naming convention.
- Runtime semantics depend on the GC 12.0.0 hardware register specification or generator database. The mask widths reveal bit layout, but not reset values, legal enum values, access direction, write-one-to-clear behavior, or required programming order.
- Similar register families exist in other GC ASIC headers, but this file is the authoritative bit layout for GC 12.0.0 consumers and should not be mechanically substituted with GC 10.x or GC 11.x definitions.

## Risks And Invariants

- Numeric fidelity is the main invariant. Wrong shifts or masks compile cleanly but can program incorrect depth/stencil state, raster bounds, VRS state, PS input routing, blend equations, or render-target behavior.
- Boundary risk: the chunk begins with only the final `DB_SHADER_CONTROL` masks. The corresponding shifts and earlier masks for that register are before line 27691.
- Boundary risk: the chunk ends at `PA_CL_CLIP_CNTL__UCP_ENA_0__SHIFT`; the remaining clip-control shifts and all masks are after line 30189.
- Repeated register families are intentionally dense: 16 viewport TL/BR pairs, 16 viewport scissor TL/BR pairs, 16 viewport transform/Z groups, 32 PS input control slots, 8 MRT blend-optimization blocks, and 8 CB blend-control blocks. Duplicate-looking values are expected, but a wrong index suffix or copied field name can redirect programming to the wrong register.
- Shift/mask pairing is an invariant for complete registers. Local checks over only this chunk must account for partial boundary registers and for generated field names that may include words such as `MASK` as semantic names.
- Packed coordinate fields often use high-half masks like `0xFFFF0000L` or reduced-width variants like `0x1FFF0000L`; consumers must range-check values before shifting because the preprocessor macros do not enforce legal field values.
- Full-width `DATA_REGISTER`, base-address, scratch, and blend-color masks do not imply all bit patterns are valid for hardware. Alignment, address high/low pairing, and color encoding rules come from consumers and hardware documentation.
- Reserved fields in `DB_DEPTH_CONTROL` and `DB_EQAA` are exposed as macros. Callers still need hardware-specific reserved-bit policy, since this header does not say whether those bits must be preserved or written as zero.
- The `L` suffix on masks is part of the generated C literal style and should be preserved to avoid accidental type/width churn in kernel bit operations.

## Unresolved Cross-Chunk References

- Earlier `DB_SHADER_CONTROL` shift and mask definitions are immediately before line 27691, so this chunk alone cannot describe the full register.
- The rest of `PA_CL_CLIP_CNTL` follows line 30189, including additional `UCP_ENA_*`, clip-mode, disable, kill, rasterization, and mask definitions.
- The file-level license, include guard, earlier GC field groups, later GC field groups, and final `#endif` are outside this range.
- Absolute MMIO addresses, register base indexes, and any generated register lists are outside this chunk, primarily in neighboring GC 12.0.0 offset/header files and AMDGPU runtime tables.
- Consumer code is needed to resolve which of these fields are programmed during graphics pipeline state emission, queue setup, KFD paths, suspend/resume, or initialization.
- Hardware documentation or the generator database is needed for access direction, reset values, valid enum names, reserved-bit policy, write-one-to-clear behavior, VRS programming sequence, blend optimization semantics, and any required synchronization before writing depth/raster/SPI/SX/CB fields.
