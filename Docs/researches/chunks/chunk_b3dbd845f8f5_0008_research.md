# Chunk Research: chunk_b3dbd845f8f5_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h`  
Line range: 17379-19745

## Scope

This chunk is a generated AMD GC 11.5.0 register shift/mask header slice. It contains only preprocessor constants grouped by register-name comments. There are no functions, structs, enums, local includes, conditionals, or executable statements in this range.

The chunk starts mid-register in `SPI_PS_INPUT_CNTL_30`, after several shift definitions from that register have already appeared in the previous chunk. It then covers shader processor interpolation/export controls, shader export formats, SX downconvert/blend optimization controls, CB blend controls, VGT draw/index/event controls, PA clip/setup/scan-converter state, DB depth/stencil/HTILE/EQAA/shader state, tessellation/NGG state, sample-location and AA-mask state, binner/conservative rasterization controls, and color-buffer target definitions through the beginning of `CB_COLOR7_INFO`. It ends mid-register after the `CB_COLOR7_INFO__LINEAR_GENERAL__SHIFT` definition, before the rest of that register's shifts and masks.

## APIs And Exports

The exported API is a set of C preprocessor macros consumed by AMDGPU register programming code:

- `<REGISTER>__<FIELD>__SHIFT` gives a bitfield shift.
- `<REGISTER>__<FIELD>_MASK` gives the already-positioned bit mask.

Major register families in this chunk include:

- `SPI_*`: pixel-shader input control continuation for `SPI_PS_INPUT_CNTL_30` and full `SPI_PS_INPUT_CNTL_31`, vertex/pixel shader export and input masks, interpolation controls, barycentric controls, scratch base registers, temporary ring sizing, and shader export format registers.
- `SX_*`: MRT format mapping disable, pixel-shader downconvert selection, blend optimization epsilon/control fields, and per-MRT blend optimizer fields `SX_MRT0_BLEND_OPT` through `SX_MRT7_BLEND_OPT`.
- `CB_BLEND*` and `CB_COLOR*`: per-render-target blend state for MRT 0-7, color control, and render-target base/view/info/attribute/FDCC/DCC base fields for color targets 0-6 plus the beginning of target 7.
- `VGT_*`, `GE_*`, `IA_*`, and `WD_*`: DMA base/size/index type, draw initiator and payload controls, events, primitive ID state, streamout opaque draw state, GS/tessellation/NGG subgroup configuration, shader-stage enablement, and generic enhance registers.
- `DB_*`: depth control, EQAA, shader control, HTILE surface, stencil-results compare state, preload region, and alpha-to-mask controls.
- `PA_CL_*`, `PA_SU_*`, and `PA_SC_*`: clip, viewport transform, VS output, NaN/Inf handling, line/point/polygon setup, primitive filtering, VRS, stereo, scan-converter mode, centroid priority, AA sample locations, AA masks, shader control, binner controls, NGG scan-converter limits, and conservative rasterization.

Several groups are mechanically repeated over hardware instances: `CB_BLEND0_CONTROL` through `CB_BLEND7_CONTROL`, `SX_MRT0_BLEND_OPT` through `SX_MRT7_BLEND_OPT`, `PA_SC_AA_SAMPLE_LOCS_PIXEL_*` for the four 2x2 pixel positions and 16 sample slots, and `CB_COLOR0_*` through `CB_COLOR6_*` with a partial `CB_COLOR7_*` sequence.

## Control Flow

There is no runtime control flow. The declarative ordering follows the generated register layout:

- A comment names each register.
- Shift macros usually appear first for each register, followed by matching mask macros.
- Repeated hardware slots use identical field layouts with numbered register prefixes.
- Full-width data/base registers collapse to a single `DATA_REGISTER`, `BASE_256B`, `OFFSET`, `SIZE`, `VALUE`, or similar field with `SHIFT 0x0` and `MASK 0xFFFFFFFFL`.

Runtime behavior is external. Driver code that includes this header combines these constants with register offsets and MMIO helper macros/functions to pack fields, write registers, decode reads, or set/clear bits.

## State Model

The macros describe hardware state rather than software-owned state. Visible state includes:

- Shader input interpolation and export state: SPI pixel input enables/addresses, VS export count, interpolation and barycentric controls, shader scratch address high/low, shader index/position/Z/color export format fields, and PS input interpolation counts.
- Render output and blending state: SX downconversion and blend optimizer programming, CB blend equations and blend factors, CB color global mode/ROP controls, and per-target color base/view/info/attribute/FDCC/DCC state.
- Primitive assembly and geometry state: VGT DMA source/index controls, draw initiation, primitive ID reset/enable, event generation, streamout opaque draw values, tessellation distribution/function parameters, LS/HS configuration, GS instance/max output state, NGG subgroup and shader-stage enables.
- Rasterization and clipping state: PA clip planes and clip-space controls, viewport transform enables, point/line/polygon setup, culling and polygon offset, VRS combiners, stereo routing, primitive filtering, sample positions, AA masks, centroid priorities, conservative rasterization, binner configuration, and scan-converter mode.
- Depth/stencil and multisampling state: DB depth comparison/write/stencil controls, EQAA sample/count settings, shader depth/export behavior, HTILE surface layout bits, stencil-result compare state, preload rectangle, alpha-to-mask offsets, and AA configuration fields.

Most fields are single-register packed bitfields. Masks define width and placement; shifts define the corresponding value alignment. Some fields occupy high bits such as `0x80000000L`, and repeated sample-location fields pack 4-bit X/Y nibbles for samples across the 32-bit word.

## Dependencies

Direct dependencies are limited to C preprocessor inclusion:

- Consumers must include this generated header before referencing the macro names.
- Consumers need companion GC 11.5.0 register offset/address headers; this file provides field shifts and masks only.
- Consumers depend on AMDGPU register access helpers that correctly apply masks and shifts when constructing MMIO values.
- Correctness depends on the ASIC register specification or generator that produced `gc_11_5_0_sh_mask.h`; this chunk does not encode reset values, access permissions, legal enum values, or sequencing rules.

There are no local type dependencies and no dependencies on functions defined elsewhere in this chunk.

## Risks And Fragility

- Boundary incompleteness: the range starts inside `SPI_PS_INPUT_CNTL_30`, so the first visible definitions are not a complete register. The range ends inside `CB_COLOR7_INFO`, leaving that register incomplete.
- Mask/shift coupling: every consumer assumes each `__SHIFT` matches its corresponding `_MASK`. A generator error or manual edit can silently corrupt adjacent hardware fields.
- Repeated-instance drift: repeated MRT, CB color target, and AA sample-location blocks look nearly identical. A single instance-specific typo can be hard to detect by inspection.
- Signedness and width: masks use `L` suffix constants, including `0xFFFFFFFFL` and high-bit masks. Consumers should treat these as unsigned register bit patterns to avoid signed-long surprises in expressions.
- Hardware access semantics are absent: fields may be read-only, write-one-to-clear, latched, timing-sensitive, or dependent on command-stream ordering. The header does not identify those semantics.
- Reserved fields are exposed in some registers, especially `DB_HTILE_SURFACE`; writing reserved masks without external policy can be unsafe.
- Cross-register consistency is external: for example, CB color target base/view/info/FDCC/DCC fields must match surface layout/compression state maintained elsewhere, and PA/DB/SPI sample and interpolation controls must agree with shader and pipeline state.

## Unresolved Cross-Chunk References

- Previous chunk: the beginning of `SPI_PS_INPUT_CNTL_30` is outside this range, including `OFFSET`, `DEFAULT_VAL`, and `FLAT_SHADE` shift definitions visible just before line 17379.
- Previous chunk: `SPI_PS_INPUT_CNTL_0` through at least `SPI_PS_INPUT_CNTL_29` likely define the earlier pixel-shader input slots that establish the repeated layout continued here.
- Next chunk: `CB_COLOR7_INFO` is incomplete; only `FORMAT__SHIFT` and `LINEAR_GENERAL__SHIFT` are present in this range. The remaining `CB_COLOR7_INFO` shifts and all masks are expected after line 19745.
- Next chunk: subsequent `CB_COLOR7_ATTRIB`, `CB_COLOR7_FDCC_CONTROL`, `CB_COLOR7_DCC_BASE`, and any later color/depth-buffer registers are outside this range.
- Whole-file context: include guards, generated-file provenance, register address definitions, enum value meanings, reset values, and access policy metadata are outside this `sh_mask` chunk.
