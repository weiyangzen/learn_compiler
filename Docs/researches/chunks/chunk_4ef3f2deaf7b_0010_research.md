# Chunk Research: chunk_4ef3f2deaf7b_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_sh_mask.h`
Line range: 22390-24813

## Scope

This chunk is a generated-style AMD GC 10.3.0 shader/register mask header slice. It contains preprocessor constants only: register-field `__SHIFT` positions and pre-shifted `_MASK` values. There are no C functions, structs, enums, runtime branches, or storage definitions in this range.

The slice starts inside the `CB_BLEND4_CONTROL` macro group, after its earlier shift definitions, and ends inside `CB_COLOR7_PITCH`, before `CB_COLOR7_PITCH__FMASK_TILE_MAX_MASK`. Within the requested range there are 2,170 `#define` lines and 254 register group comment markers.

## API Surface

The exported API is the macro namespace consumed by AMDGPU register programming code:

- `<REGISTER>__<FIELD>__SHIFT` gives the starting bit for a field.
- `<REGISTER>__<FIELD>_MASK` gives the field mask in register position.

Major register families visible in this chunk:

- Color blend state: tail of `CB_BLEND4_CONTROL`, complete `CB_BLEND5_CONTROL`, `CB_BLEND6_CONTROL`, and `CB_BLEND7_CONTROL`, covering source/destination blend factors, color/alpha combine functions, separate-alpha blend enable, blend enable, and ROP3 disable.
- State-copy and draw input controls: `CS_COPY_STATE`, `GFX_COPY_STATE`, point-size/radius registers, DMA base/address/size/index/instance registers, draw initiator/immediate data/event initiator/payload controls, primitive ID controls, instance step rates, and multi-primitive reset controls.
- Depth/stencil and shader export controls: `DB_DEPTH_CONTROL`, `DB_EQAA`, `DB_SHADER_CONTROL`, `DB_HTILE_SURFACE`, stencil-result compare state registers, preload control, and `DB_ALPHA_TO_MASK`.
- Primitive assembly, clipping, rasterization, and viewport setup: `PA_CL_*`, `PA_SU_*`, `PA_SC_*`, `PA_STEREO_CNTL`, `PA_STATE_STEREO_X`, VRS, line stipple, over-rasterization, conservative rasterization, centroid priority, AA sample-location/mask registers, binner controls, and NGG mode controls.
- Vertex/tessellation/geometry front-end controls: `VGT_OUTPUT_PATH_CNTL`, tessellation HOS registers, group primitive/vector controls, GS mode/on-chip/ring offsets/output primitive type, stream-out registers, NGG subgroup control, shader stage enable/config registers, tessellation distribution/TF parameter, GS instance count, vertex reuse, and output deallocation.
- Color target descriptors: complete repeated `CB_COLOR0` through `CB_COLOR6` register groups for base, pitch, slice, view, info, attributes, DCC control, CMASK/FMASK base and slice, clear words, and DCC base. The chunk then begins `CB_COLOR7_BASE` and `CB_COLOR7_PITCH`.

Common field patterns include 1-bit enable/disable flags, 2- to 5-bit enum selectors, packed low/high coordinate or sample fields, 11- to 22-bit tile count fields, full 32-bit payload/base/clear-word fields using `0xFFFFFFFFL`, and high-bit flags using masks such as `0x80000000L`.

## Control Flow

There is no executable control flow. The effective flow is compile-time substitution:

1. Driver code includes this generated register mask header through the ASIC register include stack.
2. Register programming helpers combine caller values with the matching shift/mask symbols.
3. The encoded value is written to, or decoded from, GPU MMIO/context registers described by companion address headers.

Hardware sequencing is implied by register semantics rather than implemented here. Fields named for update enables, draw initiators, stream-out state, shader stage enables, compression controls, and interrupt/event initiators are control points for GPU command submission paths outside this header.

## State Model

This header does not own mutable C state. It names bitfields in hardware/context state:

- Color blend and render-target state for CB blend slots 4-7 and color target slots 0-7.
- Depth/stencil state for depth testing, stencil comparisons, EQAA, HTILE layout, shader depth/stencil exports, and alpha-to-mask behavior.
- Geometry pipeline state for draw source selection, primitive grouping, tessellation limits/distribution, GS/ES/VS ring sizes and offsets, shader stage enablement, primitive ID behavior, and NGG controls.
- Rasterizer state for clipping, culling, polygon offset, line/point setup, VRS, AA sample positions, conservative rasterization, binner behavior, and screen-space shader controls.
- Stream-out state for four stream-out buffers, opaque draw offsets/fill-size values, vertex strides, and stream-out configuration.
- Color buffer state for target base addresses, tile and slice limits, view/mip selection, format/number type/component swap, CMASK/FMASK/DCC compression state, clear words, and auxiliary surface bases.

The authoritative state is in GPU registers or command processor context images. These macros are symbolic views over those bit positions.

## Dependencies

Direct dependencies are limited to the C preprocessor and consumers that reference the exact generated names. This chunk depends on consistency with:

- companion GC 10.3.0 register address headers that define the register offsets for these field masks;
- AMDGPU/DRM register access helpers that expect paired `__SHIFT` and `_MASK` symbols;
- command submission, graphics pipeline, depth/color buffer, and rasterization setup code that maps driver state into these fields;
- the generated register database or hardware specification that supplied the bit positions.

No kernel APIs, standard-library APIs, or local helper functions are invoked in this chunk.

## Risks

- Boundary incompleteness: line 22390 starts mid-register at `CB_BLEND4_CONTROL__ENABLE__SHIFT`, so earlier `CB_BLEND4_CONTROL` field shifts are outside this chunk. Line 24813 ends before `CB_COLOR7_PITCH__FMASK_TILE_MAX_MASK`.
- Silent ABI risk: these constants are hardware ABI. A wrong shift or mask compiles normally but can program unrelated bits in graphics, depth/stencil, rasterizer, stream-out, or color-buffer registers.
- Repetition risk: `CB_COLOR0` through `CB_COLOR6` repeat nearly identical layouts, as do stream-out buffer groups and AA sample-location groups. Generator or manual copy errors may be hard to detect by inspection.
- Signedness/width risk: constants use the `L` suffix and include high-bit/full-width masks such as `0x80000000L` and `0xFFFFFFFFL`; consumers should keep calculations in unsigned register-width types.
- Cross-register sequencing risk: fields for DCC/CMASK/FMASK, HTILE, shader stages, draw initiation, stream-out, and update/event controls must be programmed in a legal order by callers. This header provides encodings but no validation or ordering guarantees.

## Unresolved Cross-Chunk References

- Previous chunk must provide the start of `CB_BLEND4_CONTROL`, including its comment marker and earlier shift macros for color/alpha blend fields.
- Next chunk must provide the remainder of `CB_COLOR7_PITCH` and the rest of the `CB_COLOR7` color-target descriptor group.
- Whole-file analysis should correlate these field macros with GC 10.3.0 register offset definitions, because this file names fields but not addresses.
- Consumer behavior for draw setup, DB/CB programming, stream-out setup, NGG/tessellation configuration, and compression/tile metadata handling must be resolved in implementation files that use these macros.
