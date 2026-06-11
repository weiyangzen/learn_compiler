## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_sh_mask.h`

This chunk is a generated-style AMDGPU ASIC register bitfield header for GC 9.2.1. It contains only preprocessor constants: each hardware register field gets a `__SHIFT` value and a corresponding `_MASK`, used by driver code to compose, extract, or update 32-bit register values without hard-coded bit arithmetic.

Important visible register groups include:

- `TCP_*`: texture/cache path controls, UTCL1 GPUVM invalidation/status, and TCP perf counter filtering.
- `GDS_*`: Global Data Share VMID base/size allocation, GWS resource ownership/reset, ordered-append masks, context switch counters, and GDS enhancement/clock-gating controls.
- `RAS_*`: reliability/availability/serviceability signature control and per-block signature registers.
- `DB_*`: depth buffer render control, depth/stencil view/info/base/clear registers, compression/decompression controls, stencil state, and HTILE metadata base.
- `PA_SC_*` / `PA_CL_*`: screen/window/clip/viewport scissors, viewport Z min/max, viewport scale/offset, clip planes, raster configuration, and raster grid controls.
- `CB_*`: color target/shader masks, blend constants, and DCC control.
- `SPI_PS_INPUT_CNTL_n`: repeated pixel-shader input interpolation/attribute controls for indices `0` through the visible part of `19`.

The naming convention is the main API surface: `REGISTER__FIELD__SHIFT` gives the bit offset, while `REGISTER__FIELD_MASK` gives the already-positioned mask. Multi-bit fields are visible in masks such as `DB_RENDER_OVERRIDE__MAX_TILES_IN_DTT_MASK`, `PA_SC_RASTER_CONFIG__SE_YSEL_MASK`, and `SPI_PS_INPUT_CNTL_0__CYL_WRAP_MASK`; single-bit fields use one-bit masks. Many repeated register families encode arrays manually, such as VMIDs `0..15`, viewport scissors `0..15`, viewport scale/offset `0..15`, and shader input controls.

Dependencies are implicit: this file depends on C preprocessor inclusion by AMDGPU source files and on matching register-address headers elsewhere. This chunk provides field layouts only, not register addresses, read/write helpers, enum values, or semantic validation. Integration likely happens through low-level MMIO/register programming paths that combine these masks with register address definitions and helper macros.

Risks are mostly ABI/hardware-contract risks. A wrong shift or mask can silently program the GPU incorrectly, causing rendering corruption, VM faults, context-switch issues, hangs, or bad performance counter data. The `L` suffix means these constants are C long integer literals; consumers should still treat register values as fixed-width 32-bit quantities. Repeated generated blocks are easy to misuse by copying the wrong index, especially for VMID, viewport, and `SPI_PS_INPUT_CNTL_n` families. Reserved/unused fields such as `UNUSED`, `SPARE`, and broad `0xFFFFFFFFL` masks should not be assumed writable without hardware documentation.

Study notes: read this as a hardware schema, not executable logic. Pair each `*_MASK` with its `*_SHIFT`; masks are already shifted into register position. The address-block comments mark major GPU units: `gc_gdspdec`, `gc_rasdec`, and `gc_gfxdec0`. For compiler/backend study, the most relevant visible areas are shader input interpolation (`SPI_PS_INPUT_CNTL_*`), viewport/clip/scissor state (`PA_*`), render target/depth state (`DB_*`, `CB_*`), and VM/context state (`GDS_*`, `TCP_UTCL1_*`).
