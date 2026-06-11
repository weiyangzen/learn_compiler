## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield mask header for the `gc_9_4_2` graphics core. It defines C preprocessor constants for register field shifts and masks, letting driver code compose, extract, and validate MMIO/register packet values without hard-coded bit arithmetic.

Important visible symbol groups:

- `SPI_*`: shader export and temporary ring configuration, including position, Z, color export formats, and temporary ring wave sizing.
- `SX_*` and `CB_BLEND*_CONTROL`: color/blend pipeline controls for MRTs 0-7, blend optimization, downconversion, alpha/color blend factors, blend enable, ROP disable, and related per-target state.
- `DB_*`: depth/stencil, EQAA, shader depth behavior, HTILE/preload, alpha-to-mask, and stencil result compare state.
- `PA_*`: primitive assembly, clipping, viewport transform, rasterization, point/line/stipple state, MSAA sample locations, AA masks, binning, conservative rasterization, and NGG-related raster settings.
- `VGT_*`, `IA_*`, `WD_*`: vertex/geometry/tessellation/streamout/draw control registers, including DMA index setup, primitive IDs, shader stage enables, GS ring sizing, tessellation distribution, streamout buffers, and draw payload controls.
- `CB_COLOR[0-5]_*`: render-target color buffer state for visible MRTs 0-5, including base addresses, base extensions, view slices/mips, format info, attributes, DCC control, CMASK/FMASK/DCC metadata bases, and clear words.

The macro naming convention is consistent: `REGISTER__FIELD__SHIFT` gives the bit offset and `REGISTER__FIELD_MASK` gives the pre-shifted mask. Many repeated MRT/color-buffer blocks use identical layouts per target, which is important for table-driven setup code elsewhere.

Dependencies are implicit: this header has no functions, types, includes, or executable logic in the visible chunk. It depends on C preprocessor use by AMD DRM driver code and on matching register address definitions from companion ASIC headers. The `L` suffix on constants makes masks long integer literals; users should still cast or use helpers carefully when building 32-bit register values.

Integration role: this file is ABI/binary-tooling relevant because these constants encode hardware-facing register layouts. Driver command submission, context state programming, shader pipeline setup, and render target/depth setup code likely include this header to write exact bit patterns expected by GC 9.4.2 hardware.

Risks and study notes:

- Treat values as generated hardware contract data; manual edits are high risk.
- Some field names intentionally contain repeated words, e.g. `RAST_STREAM_MASK_MASK`, because the field itself is named `RAST_STREAM_MASK`.
- The chunk starts mid-file, with a dangling `0x01000000L`, so any preceding macro context is unavailable here.
- Reserved fields such as `VGT_GS_MODE__RESERVED_*` are exposed as masks; setting them without hardware guidance may be unsafe.
- Repeated register families should be compared mechanically if modified, since off-by-one target copies could silently corrupt GPU state.
