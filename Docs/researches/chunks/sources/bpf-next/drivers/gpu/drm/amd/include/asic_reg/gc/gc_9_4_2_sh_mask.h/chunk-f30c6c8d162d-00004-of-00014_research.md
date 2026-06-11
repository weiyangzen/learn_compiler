## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h`

Partial generated-style AMD GPU register bitfield header for GC 9.4.2. This chunk contains C preprocessor `#define`s for register field shifts and masks, mostly for GDS, DB, PA/SC/CL, CB, CP, VGT, and SPI graphics pipeline registers. It exposes symbolic constants used by driver code to pack, mask, or decode 32-bit hardware register values.

Important visible groups:

- `GDS_*`: global data share and ordered append fields, including per-VMID OA masks, GWS reset registers for resources 0-63, OA reset masks, context-switch status/counters, and enhancement/CGPG restore controls.
- `DB_*`: depth/stencil buffer controls such as render control, depth/stencil view/info, HTILE base, depth bounds, clear values, stencil ops, and compression/decompression override flags.
- `PA_SC_*` / `PA_CL_*`: scan converter, viewport, scissor, clip rectangle, raster config, edge rule, viewport Z min/max, viewport transform scale/offset, and user clip plane data fields.
- `CB_*`: color buffer target/shader masks, blend constants, and DCC control fields.
- `SPI_*`: shader processor input interpolation controls, pixel shader input control entries `SPI_PS_INPUT_CNTL_0` through `31`, PS input enable/address masks, VS export config, barycentric/interpolation control.
- `CP_*`, `VGT_*`: command processor context identifiers and primitive restart index fields.

Dependencies are intentionally minimal: this file only defines macros and has no functions, types, includes, or runtime logic in the visible chunk. Its consumers are expected to combine these constants with register addresses from companion ASIC register headers and with helper macros/functions elsewhere in the AMDGPU driver.

Integration role: these masks form the ABI-adjacent hardware programming contract between the driver and GC 9.4.2 registers. They let code express packet/register programming in named fields instead of raw bit literals, for example enabling `DB_RENDER_CONTROL__DEPTH_CLEAR_ENABLE_MASK` or placing a VMID using `GDS_OA_CGPG_RESTORE__VMID__SHIFT`.

Risks and pitfalls:

- Values are hardware-specific; using them for another GC generation can silently program wrong bits.
- Many repeated register families differ subtly. For example `SPI_PS_INPUT_CNTL_0`-`19` include `CYL_WRAP`/`PT_SPRITE_TEX`, while `20`-`31` omit those visible fields.
- Masks use `L` suffix and 32-bit-looking constants, including high-bit masks like `0x80000000L`; signedness assumptions can matter in C expressions.
- This chunk begins and ends mid-file, so header guards, includes, register address pairings, and trailing fields are not visible.

Study notes: treat this as generated register metadata, not hand-authored logic. The main learning value is mapping graphics pipeline concepts to packed MMIO fields: GDS resource resets, depth/stencil state, scissors/viewports, render target masks, interpolation inputs, and shader export/input wiring.
