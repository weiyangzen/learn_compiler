## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_1_sh_mask.h`

This chunk is a generated-style AMD GFX 8.1 register bitfield mask/shift header. It exposes C preprocessor constants of the form `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` for packing, unpacking, and documenting GPU register fields. No functions, types, includes, or executable logic are visible in this chunk.

Important symbol groups visible:

- `CP_HQD_*`: compute queue/HQD fields for EOP buffers, context save base/size/control, GDS resource state, and HQD error/status fields.
- `DB_*`: depth buffer/depth-stencil state, render control/override, EQAA, shader depth/stencil exports, HTILE, stencil refs, perf counters, debug registers, watermarks, cache/FIFO sizing, occlusion/zpass counts.
- `GB_*`, `CC_RB_*`, `GC_USER_RB_*`: graphics backend addressing, tile/macro-tile modes, backend maps, render backend redundancy/disable, EDC/RAS-related configuration.
- `GRBM_*`: graphics register bus manager status, soft reset, indexing/broadcast selection, read/write error reporting, trap registers, scratch registers, global/per-SE perf counters.
- `PA_CL_*`, `PA_SU_*`, `PA_SC_*`: primitive assembly clipper/setup/scan-converter state including viewport transforms, clipping/culling controls, scissor rectangles, AA sample locations, raster config, line/stipple state, screen extents, perf counters, debug/trap controls.
- `COMPUTE_*`, `CSPRIV_*`: compute dispatch dimensions/start/restart, program address/resource descriptors, VMID, static CU masks, temp-ring sizing, user SGPR data registers, thread trace metadata, private queue connection fields.
- `RLC_*`, `SMU_RLC_*`, `CGTT_RLC_*`: run-list/controller control, safe mode handshakes, memory sleep, clocks, perf counters, load balancing, microcode/debug access, BIST/ROM controls.

Dependencies are implicit: users need matching register address definitions elsewhere, likely a companion `*_d.h` or similar header. This file only provides bit masks and shifts, so it must be used with register read/write helpers and correct 32-bit integer operations supplied by surrounding DRM/AMDGPU code.

Integration role: this is ABI-adjacent hardware programming data. Driver code can construct register values by shifting field values by `__SHIFT` and masking with `_MASK`, or decode register reads by applying the mask and shift. The constants encode the GFX 8.1 hardware contract and are not policy code.

Risks and cautions:

- The chunk starts and ends mid-file, including a leading fragment `TUS__SHIFT 0x0` and trailing partial `#define RLC_ROM`, so file guards, provenance comments, and adjacent definitions are not visible.
- Several fields include names like `RESERVED`, debug-only fields, clock overrides, soft reset bits, safe mode bits, and trap controls; misuse in live driver paths could hang or reset GPU blocks.
- Masks are raw 32-bit constants. Callers must avoid sign/width mistakes, especially with high-bit masks such as `0x80000000`.
- Repeated indexed register families, such as `GB_TILE_MODE0..31`, viewport/scissor `0..15`, and per-SE perf counters, are easy to mismatch by index.

Study notes: read this file as a hardware register map, not as normal application logic. The naming convention is the main API: `REGISTER__FIELD_MASK` identifies bit positions, and `REGISTER__FIELD__SHIFT` gives the right shift for encoded field values. Cross-reference any use with the companion register-address header and the GPU programming sequence that writes these registers.
