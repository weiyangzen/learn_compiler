## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h`

Partial generated-style C header defining AMD GC 11.0.3 graphics register field shifts and masks. This chunk contains only `#define` constants, no functions, types, includes, or executable logic.

Purpose: provide bitfield layout constants for programming GPU registers, using a consistent `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` naming scheme. These values are ABI/hardware-contract relevant: incorrect masks or shifts would cause the driver to write wrong register bits.

Important visible register groups:
- Viewport/scissor/depth: `PA_SC_VPORT_SCISSOR_10..15_*`, `PA_SC_VPORT_ZMIN/ZMAX_0..15`, `PA_CL_VPORT_*_0..15`.
- Raster/tile/VRS: `PA_SC_RASTER_CONFIG`, `PA_SC_RASTER_CONFIG_1`, `PA_SC_TILE_STEERING_OVERRIDE`, `PA_SC_VRS_*`.
- Color/depth/blend: `CB_*`, `DB_*`, `SX_*`, including blend control for MRTs `0..7`.
- Shader/interpolation: `SPI_PS_INPUT_CNTL_0..31`, `SPI_PS_INPUT_ENA`, `SPI_PS_INPUT_ADDR`, `SPI_INTERP_CONTROL_0`, `SPI_PS_IN_CONTROL`, `SPI_SHADER_*`.
- Geometry/draw/clipping: `VGT_*`, `GE_MAX_OUTPUT_PER_SUBGROUP`, `PA_CL_CLIP_CNTL`, `PA_SU_SC_MODE_CNTL`, `PA_CL_VTE_CNTL`, `PA_CL_VS_OUT_CNTL`, `PA_CL_NANINF_CNTL`, primitive filter controls.
- The chunk ends mid-definition at `PA_CL_NGG_CNTL__VERTEX_RE...`, so that register block is incomplete in this view.

Dependencies/integration: these macros are intended to be consumed by AMD DRM driver code that packs and extracts register fields. The paired register-address header is not visible here, but the `*_sh_mask.h` pattern implies this file supplies field-level layout rather than register offsets.

Risks:
- Generated repetition makes manual edits risky; repeated structures like `SPI_PS_INPUT_CNTL_0..31`, `CB_BLEND*_CONTROL`, and viewport arrays must stay internally consistent.
- Some visible series intentionally differ: `SPI_PS_INPUT_CNTL_0..19` include `PT_SPRITE_TEX` fields, while `20..31` in this chunk do not. Consumers must not assume all indexed registers have identical fields.
- Full-width masks such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` should be used with unsigned 32-bit register values to avoid signedness surprises.
- Because this is a partial chunk, file guards, generated provenance, and later definitions are unavailable and should not be assumed.

Study notes: treat this file as hardware data, not algorithmic code. The key skill is recognizing register families and using the exact mask/shift pair for field packing, typically `(value << SHIFT) & MASK`. For compiler or binary-tooling study, this is useful as an example of C preprocessor constants encoding an external binary interface: the semantic contract lives in numeric bit positions rather than control flow.
