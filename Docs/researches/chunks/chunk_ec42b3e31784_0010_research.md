# Chunk Research: chunk_ec42b3e31784_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h`
Line range: 22344-24800

## Scope

This chunk is a generated-style AMD GC 10.1 register bitfield header slice. It contains C preprocessor `#define` constants for register field shifts and masks, plus `//REGISTER_NAME` separator comments. There are no functions, structs, enums, storage definitions, or executable statements in this line range.

The visible API follows the standard AMDGPU register-header convention:

- `<REGISTER>__<FIELD>__SHIFT` gives the field start bit.
- `<REGISTER>__<FIELD>_MASK` gives the pre-shifted field mask.

The chunk contains 2164 `#define` entries. It starts in the middle of `PA_SC_VPORT_SCISSOR_13_TL` and ends in the middle of `VGT_GS_ONCHIP_CNTL`, so both boundaries are incomplete.

## API Surface

Major register groups visible in this chunk:

- PA/SC viewport and raster setup: tail of viewport scissor 13, viewport scissor 14-15, `PA_SC_VPORT_ZMIN_0` through `PA_SC_VPORT_ZMAX_15`, raster configuration, screen extent, tile steering override, grid distribution, line stipple, stereo, and point/line size controls.
- CP context identity/perf bits: `CP_PERFMON_CNTX_CNTL`, `CP_PIPEID`, `CP_RINGID`, and `CP_VMID`.
- VGT draw and topology controls: max/min vertex index, index offset, multi-primitive reset index, DMA base/init/event registers, immediate data, output path, tessellation/HOS controls, group primitive/vector controls, geometry shader mode, and the start of on-chip GS control.
- CB/SX color and blending controls: GL2 cache policy, blend constants, DCC control, coverage output, pixel shader downconvert, blend optimization epsilon/control, per-MRT blend optimization, `CB_BLEND0_CONTROL` through `CB_BLEND7_CONTROL`, copy-state markers, and `CB_COLOR_CONTROL`.
- DB depth/stencil controls: stencil operations and references, depth control, EQAA, and shader depth/stencil export behavior.
- PA/CL clipping and viewport transform controls: `PA_CL_VPORT_*` scale/offset registers for viewports 0-15, six user clip plane vectors, programmable near clip Z, clip control, VTE control, VS output control, NaN/Inf behavior, object/primitive ID control, and NGG control.
- SPI shader interpolation/export controls: `SPI_PS_INPUT_CNTL_0` through `_31`, VS output export configuration, PS input enable/address masks, interpolation control, PS input control, barycentric control, temporary ring size, and shader index/position/Z/color export formats.
- Primitive filtering/rasterization policy: primitive filter controls, small primitive filter controls, over-rasterization control, and culling/raster mode flags.

Common field layouts include:

- Full 32-bit float or integer payload registers with `DATA_REGISTER`, `VPORT_*`, `BLEND_*`, `MAX_INDX`, or tessellation min/max masks of `0xFFFFFFFFL`.
- Repeated 16-bit lower/upper fields such as stencil reference/masks, point width/height, point min/max size, and line pattern/repeat fields.
- Packed 4-bit nibbles for shader color formats, downconvert selectors, blend optimization epsilon, and vector conversion/offset fields.
- Per-MRT repeated control layouts for MRT0-MRT7 blend state and SX optimization state.
- High-bit enable/status/policy fields using masks such as `0x40000000L`, `0x80000000L`, `0xF0000000L`, and `0xFFFF0000L`.

## Control Flow

There is no runtime control flow in this chunk. The only behavior is compile-time macro substitution by consumers:

1. AMDGPU GC 10.1 code includes this generated mask header together with matching register offset headers.
2. Register helper macros or inline routines combine caller values with the `__SHIFT` and `_MASK` constants.
3. The resulting packed values are written to, or decoded from, GPU hardware registers.

Hardware sequencing is implied by register names, not implemented here. Consumers must handle state ordering for viewport setup, shader export/interpolation programming, render target blending, depth/stencil state, VGT draw setup, NGG/GS mode, cache/DCC policy, and copy-state transitions outside this header.

## State Model

This header owns no C state. It describes symbolic views of hardware-backed graphics pipeline state:

- PA/SC/CL state covers viewport bounds and Z ranges, viewport transforms, clip planes, clip/cull flags, rasterizer mode, primitive filtering, stereo mapping, line stipple, and point/line sizes.
- SPI state covers pixel shader input interpolation mapping, barycentric input enables and addresses, temporary ring sizing, and shader export format declarations.
- SX/CB state covers render-target downconversion, blend optimization, blend equations/factors, blend constants, color control, coverage output, DCC and GL2 cache policy.
- DB state covers depth/stencil compare/write behavior, front/back stencil reference/masks, EQAA sample policy, and shader depth/stencil/mask export rules.
- VGT state covers vertex index bounds, index offsets, DMA draw initiation, primitive grouping, tessellation/HOS mode, output path selection, and geometry shader operating mode.
- CP state exposes the current pipe/ring/VMID and context perfmon enable field.

The mutable state lives in GPU registers; these macros are constants used to preserve bitfield layout when software reads, modifies, or writes those registers.

## Dependencies

Direct dependencies are limited to the C preprocessor and the downstream code that expects these exact generated symbol names. This header supplies bit positions and masks but not register addresses; consumers must pair it with matching GC 10.1 address headers, likely in the same `asic_reg/gc` include family.

Typical downstream users are AMDGPU command submission, graphics pipeline state emission, shader setup, render backend/color/depth state programming, and register access helpers that form packed register values from shift/mask pairs. The authoritative source for numeric correctness is the AMD register database or generator that produced this header.

## Risks

- Boundary incompleteness: line 22344 begins with `PA_SC_VPORT_SCISSOR_13_TL__WINDOW_OFFSET_DISABLE__SHIFT` without the earlier `TL_X` and `TL_Y` shift definitions from the same register; line 24800 stops after only `VGT_GS_ONCHIP_CNTL__ES_VERTS_PER_SUBGRP_MASK`.
- Generated repetition risk: large repeated blocks for 16 viewports, 32 PS input controls, 8 MRT blend controls, and paired group vector controls are vulnerable to generator or copy/paste drift where one instance silently differs.
- Width and signedness risk: masks use `L` suffixes, including high-bit and all-bit masks such as `0x80000000L`, `0xF0000000L`, `0xFFFF0000L`, and `0xFFFFFFFFL`; consumers should use unsigned 32-bit register types to avoid signed conversion surprises.
- Reserved-field risk: `VGT_GS_MODE` exposes `RESERVED_*` masks in this chunk. Callers should avoid setting reserved bits unless existing hardware programming tables explicitly require them.
- Hardware ordering risk: fields for draw initiation, cache policy, DCC control, shader export format, DB shader control, and GS/NGG mode can have ordering requirements relative to command processor packets and pipeline flushes that are not represented in this header.
- Cross-register consistency risk: viewport, clip, shader input, blend, and depth/stencil state are split across many registers. Correct behavior depends on consumers programming consistent sets, not individual masks in isolation.

## Unresolved Cross-Chunk References

- Previous chunk must provide the start of `PA_SC_VPORT_SCISSOR_13_TL`, including its register separator and earlier field definitions.
- Next chunk must provide the remaining `VGT_GS_ONCHIP_CNTL` fields and masks after `ES_VERTS_PER_SUBGRP_MASK`.
- Whole-file analysis should correlate these shift/mask macros with the matching GC 10.1 register offset header and any generated enum/value headers.
- Runtime programming order and legal field values must be resolved in AMDGPU GC/GFX state emission sources that consume these macros, not in this macro-only chunk.
