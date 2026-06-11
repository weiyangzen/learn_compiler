## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h`

**Purpose:** This chunk is a generated-style AMD GPU register field header for GC 11.0.0 shader/graphics hardware. It defines C preprocessor constants for register bitfield shifts and masks, letting driver code compose, extract, or validate 32-bit MMIO/packet register values without hard-coded bit positions.

**Important symbols/configuration:** The visible definitions cover many graphics pipeline blocks:

- `PA_SC_*`: viewport scissor rectangles, viewport Z min/max, raster/tile steering, VRS rate surface/feedback base and cache controls.
- `PA_CL_*`: viewport scale/offset registers for viewports 0-15, user clip planes, clipping/VTE/VS output controls, NaN/Inf handling, point size/radius state, NGG control.
- `SPI_*`: pixel shader input controls `SPI_PS_INPUT_CNTL_0` through `SPI_PS_INPUT_CNTL_31`, shader export formats, interpolation, barycentric control, scratch base, temporary ring sizing.
- `CB_*` / `SX_*`: color buffer blend constants, blend controls for MRT0-MRT7, color/depth interaction, downconvert and blend optimization controls.
- `DB_*`: depth/stencil state including stencil ops, depth control, EQAA, shader depth/stencil export behavior.
- `VGT_*` / `GE_*`: draw initiator, DMA base, primitive reset index, event address, geometry output limits.
- Small command/context fields: `CP_PIPEID`, `CP_RINGID`, `CP_VMID`, `CP_PERFMON_CNTX_CNTL`, `CONTEXT_RESERVED_REG*`.

The naming convention is consistent: `REGISTER__FIELD__SHIFT` gives the bit offset and `REGISTER__FIELD_MASK` gives the masked field position. Full-width data registers use shift `0x0` and mask `0xFFFFFFFFL`.

**Dependencies:** The chunk itself has no includes, functions, types, or executable code. It depends on consumers knowing the matching register addresses from companion headers and using these masks with kernel/driver bitfield helpers or manual shifts. The `L` suffix makes constants long integer literals, which matters in C expression typing.

**Integration role:** This header is ABI/binary-tooling-relevant because these constants encode the hardware programming interface. Driver command submission, GPU initialization, shader state setup, blend/depth/raster configuration, and register dumps can rely on these exact masks to produce hardware-visible binary values.

**Risks:** Values are hardware-contract data, so copy/paste or generation errors can silently program the wrong field. Repeated register families, such as 16 viewport states and 32 pixel shader input controls, are especially prone to off-by-one or missing-field drift. The chunk starts mid-definition and ends truncated at `PA_CL_NGG_CNTL__INDEX_BUF_EDGE_FLAG_ENA_MASK`, so this view alone is not sufficient to verify file guards, generation metadata, neighboring field continuity, or the complete `PA_CL_NGG_CNTL` masks.

**Study notes:** Treat this file as data, not logic. To understand a driver write, pair the register address macro with these `*_SHIFT`/`*_MASK` constants and decode fields one register at a time. Watch for repeated patterns: `SPI_PS_INPUT_CNTL_0..19` include point-sprite texture fields, while `20..31` visibly omit `PT_SPRITE_TEX` and `PT_SPRITE_TEX_ATTR1`, suggesting different field layouts within the same register family in this visible chunk.
