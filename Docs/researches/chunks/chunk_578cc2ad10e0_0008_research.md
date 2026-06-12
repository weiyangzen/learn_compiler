# Chunk Research: chunk_578cc2ad10e0_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_sh_mask.h`
Line range: 17211-19605

## Scope

This chunk is a middle slice of the generated GFX9.1 graphics-core shift/mask header. It contains C preprocessor register-field constants for the `gc_grbmdec` ASIC register block: each register section is introduced by a `//REGISTER_NAME` comment followed by `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` macros.

The range is data-only header content. It has no functions, structs, enums, executable statements, or include directives. The visible slice starts with the final three mask macros for `SPI_PS_INPUT_CNTL_14`, then covers complete groups for shader interpolation/input, color blending, depth/stencil and clip/raster state, VGT geometry/tessellation/streamout controls, sample-location state, conservative rasterization, and the beginning of color buffer render-target state. It ends inside `CB_COLOR1_INFO`, after `CB_COLOR1_INFO__COMP_SWAP_MASK`.

Within the requested range there are 2,175 `#define` lines spanning 221 visible register prefixes. The register families by prefix are mainly `SPI` pixel-shader input/output state, `SX` shader export/blend optimization state, `CB` color buffer state, `DB` depth buffer state, `PA` primitive assembly/scan converter state, and `VGT` vertex geometry/tessellation state, with small `IA` and `WD` enhancement sections.

## APIs And Data Defined

- Public API surface is preprocessor macros named `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- `__SHIFT` constants define the bit offset for a field within a 32-bit register word.
- `_MASK` constants define the corresponding bit mask, usually with an `L` suffix and a full-width hexadecimal literal.
- The macros are consumed by AMDGPU register-programming helpers and packet-building code through token-pasting conventions. The chunk supplies field layout only; register offsets live in the matching `gc_9_1_*_offset.h` headers.

Major visible register groups include:

- `SPI_PS_INPUT_CNTL_15` through `SPI_PS_INPUT_CNTL_31`, plus the tail of `SPI_PS_INPUT_CNTL_14`. Inputs 15-19 include `CYL_WRAP` and point-sprite texture fields; inputs 20-31 omit those fields and retain offset/default/flat-shade/duplicate/FP16/default-attr/valid fields.
- `SPI_VS_OUT_CONFIG`, `SPI_PS_INPUT_ENA`, `SPI_PS_INPUT_ADDR`, `SPI_INTERP_CONTROL_0`, `SPI_PS_IN_CONTROL`, `SPI_BARYC_CNTL`, `SPI_TMPRING_SIZE`, and shader export format registers for position, Z, and color outputs.
- `SX_PS_DOWNCONVERT`, `SX_BLEND_OPT_EPSILON`, `SX_BLEND_OPT_CONTROL`, and `SX_MRT0_BLEND_OPT` through `SX_MRT7_BLEND_OPT`, defining per-render-target blend/downconvert optimization fields.
- `CB_BLEND0_CONTROL` through `CB_BLEND7_CONTROL`, `CB_MRT0_EPITCH` through `CB_MRT7_EPITCH`, `CB_COLOR_CONTROL`, and render-target metadata beginning with `CB_COLOR0_*` and `CB_COLOR1_*`.
- `DB_DEPTH_CONTROL`, `DB_EQAA`, `DB_SHADER_CONTROL`, `DB_HTILE_SURFACE`, stencil-results compare registers, preload control, and `DB_ALPHA_TO_MASK`.
- `PA_CL_*`, `PA_SU_*`, and `PA_SC_*` groups for clip control, viewport transform, VS output use flags, NaN/Inf handling, line stipple, primitive filtering, point/line size, scan-converter modes, centroid priority, AA config, sample locations, binning, NGG scan-converter mode, and conservative rasterization.
- `VGT_*` groups for DMA draw setup, events, tessellation, grouped primitive/vector configuration, GS mode/on-chip parameters, streamout, shader-stage enablement, LS/HS/GS/TF parameters, primitive ID/reset, instance stepping, vertex reuse, and output deallocation.

## Control Flow

There is no runtime control flow in this chunk. The macros affect later control flow indirectly by determining which bits are set or extracted when driver code programs GPU registers.

Typical consuming flow is:

1. GFX9.1 code includes this generated shift/mask header and a matching offset header.
2. Driver helpers build a 32-bit register value with field values shifted by `REGISTER__FIELD__SHIFT` and bounded or cleared with `REGISTER__FIELD_MASK`.
3. The value is written to a graphics register through MMIO or command-stream packet emission.
4. Hardware pipeline behavior changes according to the programmed fields, such as pixel interpolation, blend equation selection, depth test policy, primitive filtering, tessellation routing, streamout, sample locations, or color target compression.

Because the content is macro-only, there are no branches, loops, calls, locks, allocation paths, or error paths to inspect in the chunk itself.

## State And Data Effects

- The chunk has no mutable software state. All definitions are compile-time constants.
- The constants describe mutable hardware state in the GFX pipeline. Consumers may use them to program shader input interpolation, barycentric calculation, shader export formats, render-target blending, depth/stencil behavior, clip/rasterizer modes, tessellation/geometry shader operation, streamout buffers, MSAA sample positions, binning, conservative rasterization, and color buffer layout/compression state.
- Repeated per-target and per-stream sections encode regular hardware arrays: 8 blend targets, 8 MRT epitch registers, 4 streamout buffers, 16 centroid/sample-distance nibbles, 16 MSAA sample coordinate pairs per 2x2 pixel pattern, and render-target slots beginning with color target 0 and color target 1.
- Some fields are single-bit enables or disables, while others are packed multi-bit enums or numeric fields. For example, `CB_BLENDn_CONTROL` has 5-bit blend factor fields and 3-bit combine-function fields; `PA_SC_AA_SAMPLE_LOCS_*` packs eight 4-bit coordinates in one word; `VGT_SHADER_STAGES_EN` packs stage modes and NGG/primgen controls.
- Numeric correctness is the only behavior in this file. A wrong mask or shift compiles cleanly but can corrupt unrelated fields in the same register word.

## Dependencies

- This header depends on C preprocessor macro inclusion. It is guarded earlier in the file by `_gc_9_1_SH_MASK_HEADER`; the guard opening and closing are outside this chunk.
- Register offsets and base addresses are not present here. Consumers must pair these field constants with matching GFX9.1 offset definitions, typically from nearby generated `gc_9_1_*_offset.h` files.
- Consumer code depends on exact generated names. AMDGPU helpers commonly form field names through macro/token-paste patterns, so the spelling of register, field, `__SHIFT`, and `_MASK` suffixes is part of the API.
- The field meanings correspond to GFX9.1 hardware blocks: SPI, SX, CB, DB, PA, VGT, IA, and WD. This header does not validate field values; legal enum ranges and sequencing constraints live in hardware documentation and consuming driver logic.
- Similar generated headers for other ASIC generations contain homologous macro names. They are useful for comparison but are not interchangeable because generation-specific fields and reserved bits can differ.

## Risks And Invariants

- The central invariant is exact generated-register-map fidelity. Manual edits to any literal can silently program the wrong bitfield.
- Every complete field should normally appear as a matched `__SHIFT` and `_MASK` macro. Chunk-local validation must account for the fact that the range starts and ends in the middle of register sections.
- Boundary risk at the start: lines 17211-17213 are only the tail masks for `SPI_PS_INPUT_CNTL_14`; its corresponding shifts and earlier masks are in the previous chunk.
- Boundary risk at the end: `CB_COLOR1_INFO` is incomplete in this chunk. The remaining masks after `COMP_SWAP_MASK`, including fast-clear/compression/blend/DCC-related masks, continue in the next chunk.
- Many register sections are generated repetitions with small differences. For example, `SPI_PS_INPUT_CNTL_15`-`19` include cylindrical wrap and point-sprite fields while `20`-`31` do not; blindly normalizing those sections would be wrong.
- Fields named with `_MASK` as part of the hardware field can produce macro names such as `VGT_STRMOUT_CONFIG__RAST_STREAM_MASK_MASK` and `PA_SC_MODE_CNTL_1__KILL_PIX_POST_DETAIL_MASK_MASK`. These doubled `MASK` suffixes are intentional naming consequences, not duplicate definitions.
- Several masks occupy high bits, including `0x80000000L` and `0xF0000000L`; consumers should use unsigned-width-safe operations when combining values to avoid signed overflow or sign-extension surprises.
- Reserved fields in `VGT_GS_MODE` are explicitly exposed as masks and shifts. Driver code should preserve hardware-required values and avoid treating reserved fields as free software state.
- Render-target register groups are slot-indexed. Copying `CB_COLOR0_*` field constants to later targets is only safe when the generated headers show identical layout for that ASIC.

## Unresolved Cross-Chunk References

- The full `SPI_PS_INPUT_CNTL_14` definition begins before line 17211 and must be read from the previous chunk for complete field coverage.
- The rest of `CB_COLOR1_INFO`, plus later `CB_COLOR1_*` registers and subsequent color targets, continue after line 19605.
- The matching offset header is needed to know actual MMIO/register addresses for every register named here.
- Consuming AMDGPU source files are outside this chunk; this report cannot identify every runtime path that programs these fields without following includes and register table macros in the wider driver.
- Hardware enum values for fields such as blend factors, compare functions, shader-stage modes, primitive types, swizzle modes, DCC controls, and sample-count encodings are not defined in this slice.
- The generator/source database that produced `gc_9_1_sh_mask.h` is not visible, so intentional generation differences between GFX9.1 and adjacent ASIC versions must be verified outside the chunk.
