# Chunk Research: chunk_8bd7ce01ee48_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_sh_mask.h`
Line range: 17193-19595

## Scope

This chunk is a generated-style AMD GC 9.2.1 shader/header register mask section. It contains only C preprocessor constants: `#define` entries for bit-field shifts and masks, separated by `//REGISTER_NAME` comments. There are no functions, structs, includes, runtime branches, or data definitions with storage.

The slice starts mid-register at `SPI_PS_INPUT_CNTL_19__CYL_WRAP__SHIFT` and ends mid-register at `CB_COLOR2_ATTRIB2__MIP0_HEIGHT_MASK`. Within the requested range there are 2,173 `#define` entries spanning 230 visible register prefixes.

## APIs And Macro Surface

The exposed API is the macro namespace consumed by AMDGPU register programming code. Each register field usually appears as a pair:

- `REGISTER__FIELD__SHIFT`: bit offset of the field.
- `REGISTER__FIELD_MASK`: bit mask for the field in the register value.

Major macro groups in this chunk:

- Pixel shader input interpolation/control: `SPI_PS_INPUT_CNTL_19` through `SPI_PS_INPUT_CNTL_31`, `SPI_PS_INPUT_ENA`, `SPI_PS_INPUT_ADDR`, `SPI_INTERP_CONTROL_0`, `SPI_PS_IN_CONTROL`, `SPI_BARYC_CNTL`, `SPI_TMPRING_SIZE`, and shader position/Z/color format registers.
- Shader export and blend optimization: `SX_PS_DOWNCONVERT`, `SX_BLEND_OPT_EPSILON`, `SX_BLEND_OPT_CONTROL`, and `SX_MRT0_BLEND_OPT` through `SX_MRT7_BLEND_OPT`.
- Color blend controls: `CB_BLEND0_CONTROL` through `CB_BLEND7_CONTROL`, plus `CB_COLOR_CONTROL`.
- Primitive assembly, clipping, setup, tessellation, geometry, streamout, and draw control: many `VGT_*`, `PA_CL_*`, `PA_SU_*`, `PA_SC_*`, `IA_ENHANCE`, and `WD_ENHANCE` masks.
- Depth/stencil/DB controls: `DB_DEPTH_CONTROL`, `DB_EQAA`, `DB_SHADER_CONTROL`, `DB_HTILE_SURFACE`, `DB_SRESULTS_COMPARE_STATE0/1`, `DB_PRELOAD_CONTROL`, and `DB_ALPHA_TO_MASK`.
- Multisample/scissor sample configuration: `PA_SC_AA_CONFIG`, centroid priority registers, `PA_SC_AA_SAMPLE_LOCS_PIXEL_*`, and AA mask registers.
- Render-target color-buffer descriptors: complete `CB_COLOR0_*` and `CB_COLOR1_*` base, view, info, attrib, DCC, CMASK, FMASK, clear word, and base extension masks; the start of `CB_COLOR2_BASE`, `CB_COLOR2_BASE_EXT`, and `CB_COLOR2_ATTRIB2`.

Representative high-width address/value fields in this chunk use full-register masks such as `0xFFFFFFFFL` for base addresses, immediate data, copy state, draw sizes, polygon offset float payloads, and clear words. Extended address registers generally expose low 8-bit extension masks such as `0x000000FFL`.

## Control Flow

There is no executable control flow in this chunk. Any effective control flow is external: driver code selects registers, combines field values with the `*_SHIFT` and `*_MASK` constants, then emits packets or MMIO writes elsewhere.

The macros do encode hardware control choices that affect later pipeline behavior:

- SPI input macros control pixel shader attribute validity, defaults, flat shading, duplication, FP16 interpolation mode, and point-sprite/cylindrical wrapping for some input slots.
- SX and CB blend macros control down-conversion, blend optimization decisions, MRT blend equations, blend factors, and logic operations.
- VGT/PA macros configure primitive topology paths, tessellation/geometry shader stages, viewport transform and clipping, line/point/rasterization modes, streamout, and draw initiators.
- DB macros configure depth/stencil tests, Z export behavior, EQAA/sample count, HTILE behavior, and alpha-to-mask.
- CB color target macros configure render-target addresses, view slices, format/type/swap, DCC/CMASK/FMASK compression metadata, and clear color words.

## State

No local state is declared. The persistent state represented here is hardware register bit layout. The macro naming convention ties each field to a register and therefore to GPU pipeline state programmed outside this header.

Important state domains visible in this range:

- SPI pixel shader input state for input slots 19-31 and aggregate input enable/address bitmaps.
- Shader output/export state including position, Z, and color formats.
- Blend and render target state for up to 8 MRT blend controls and the first two color targets.
- Rasterizer, clipper, primitive assembly, tessellation, geometry, streamout, and NGG-related state.
- Depth/stencil and sample/rasterization state.
- Color-buffer compression/addressing state: base addresses, base extensions, DCC, CMASK, FMASK, slice/mip views, format metadata, and clear values.

## Dependencies

This header chunk depends on the surrounding generated register header contract:

- Register address macros are expected to live in companion `*_offset.h` or adjacent generated headers; this chunk supplies field shifts and masks only.
- Consumers must include this header before using the macro constants and must use integer types wide enough for 32-bit masks.
- The `L` suffix on mask constants follows the generated kernel-header style; callers must avoid sign-sensitive assumptions for masks with bit 31 set, such as `0x80000000L`.
- Correct use depends on AMD GC 9.2.1 hardware semantics documented outside this source file. The names identify fields, but enumerated values for many fields are not defined in this chunk.

## Risks

- Boundary truncation: the chunk begins after the initial `SPI_PS_INPUT_CNTL_19` comment and its first fields (`OFFSET`, `DEFAULT_VAL`, `FLAT_SHADE`) and ends before the remaining `CB_COLOR2_ATTRIB2` masks and subsequent `CB_COLOR2_*` registers. A merged per-file view must include adjacent chunks for complete register definitions.
- Generated macro consistency is critical. A wrong shift or mask silently corrupts hardware programming; there are no local compile-time checks tying masks to shifts.
- Some register families are repetitive (`CB_BLEND0_CONTROL` through `CB_BLEND7_CONTROL`, AA sample location blocks, MRT blend opt blocks). Copy-generation errors could affect only one instance and be difficult to spot manually.
- Full-width masks and high-bit masks can interact poorly with signed `long` assumptions on unusual build targets, although Linux kernel targets normally handle these generated constants as intended.
- Several fields control compression, DCC, FMASK/CMASK, HTILE, and rasterization. Misprogramming them can cause rendering corruption, GPU faults, or hangs, but this chunk does not contain the code that validates field values.
- Many fields have hardware-specific enumerations implied by field width only. This chunk does not define legal enum values or cross-field constraints, so consumers must rely on other AMDGPU code or hardware docs.

## Unresolved Cross-Chunk References

- `SPI_PS_INPUT_CNTL_19` is incomplete at the start of this chunk. Lines before 17193 contain the register comment and initial shift definitions for `OFFSET`, `DEFAULT_VAL`, and `FLAT_SHADE`.
- `SPI_PS_INPUT_CNTL_18` and earlier input control slots precede this range and are needed to confirm pattern consistency across all PS input controls.
- `CB_COLOR2_ATTRIB2` is incomplete at the end of this chunk. Lines after 19595 contain at least the remaining `MIP0_WIDTH_MASK` and `MAX_MIP_MASK`, and likely the rest of the `CB_COLOR2_*` render-target family.
- Complete color target coverage likely continues with `CB_COLOR2_*` through higher MRT slots in later chunks; this chunk fully covers only `CB_COLOR0_*` and `CB_COLOR1_*`.
- Register address definitions, enum values, and call sites that use these masks are outside this chunk and are required to determine actual programming sequences and validation logic.
