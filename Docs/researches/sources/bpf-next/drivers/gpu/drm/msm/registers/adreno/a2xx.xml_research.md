# Research: sources/bpf-next/drivers/gpu/drm/msm/registers/adreno/a2xx.xml

Source group: `group-001722-b9c7e2f9c23c`
Grouped report: `Docs/researches/groups/group-001722-b9c7e2f9c23c_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/registers/adreno/a2xx.xml`
- Purpose: XML register database for Adreno A2xx GPUs, describing register addresses, bitfields, enums, arrays, and texture-state layouts in a schema-driven form. It looks intended for generated register helpers, packet decoders, or trace tooling rather than runtime logic by itself.
- Dependencies/configuration: imports `freedreno_copyright.xml`, `adreno/adreno_common.xml`, and `adreno/adreno_pm4.xml`, and relies heavily on imported shared types such as `adreno_compare_func`, `adreno_rb_depth_format`, `adreno_reg_xy`, `adreno_rb_blend_factor`, `adreno_stencil_op`, and `vgt_draw_initiator`. The top-level schema is `rules-fd.xsd`.
- Important symbols:
  - Large enum catalog for A2xx-specific ABI values: color/surface formats (`a2xx_colorformatx`, `a2xx_sq_surfaceformat`), shader/export behavior (`a2xx_sq_ps_vtx_mode`, `a2xx_sq_sample_cntl`), raster/clip state (`a2xx_dx_clip_space`, `a2xx_pa_*` enums), copy/blend modes, and many per-block perf counter selectors.
  - `domain name="A2XX"` is the main register map. It covers MMU (`MH_MMU_*`), RBBM/interrupts/power overrides, CP perfmon, SQ program and const management, RB color/depth/blend state, PA/SC viewport/scissor/rasterization, VGT draw/event control, VSC binning, and many perf counter registers.
  - `domain name="A2XX_SQ_TEX"` models six texture-state dwords with sampler/format/swizzle/filter/LOD/border fields.
  - Notable structured definitions: `a2xx_vgt_current_bin_id_min_max` bitset, `VSC_PIPE` array, and many `shr=` fields encoding hardware alignment units.
- Integration role: this is the hardware contract layer for A2xx register programming. Other code can consume it to encode PM4 state, decode register dumps, map perf counters, and keep per-generation register semantics separate from higher-level driver logic.
- Risks/quirks:
  - Several comments explicitly mark uncertainty or reverse-engineered behavior, for example `CP_PERFMON_CNTL` width, `MH_MMU_CONFIG` generation applicability, and register naming collisions.
  - There are aliasing/duplicate offsets such as `0x0c80/0x0c81` named both `GRAS_*` and `PA_SU_*`, so consumers must tolerate multiple names for one address.
  - Mixed chip-specific entries (`A220_*`, `A225_*`, `UNKNOWN_*`) show this is not a clean single-SKU spec; generic code must gate usage by exact GPU revision.
  - Shifted address/pitch/base fields (`shr="5"`, `shr="12"`, etc.) are ABI-critical; treating raw values as byte units would misprogram memory layout.
- Study notes:
  - Perf support is especially broad here; the file doubles as a block-by-block perf selector catalog.
  - `SQ_PROGRAM_CNTL` has an important doc note: “0 registers used” is encoded via a high-bit convention, not just zero.
  - Texture state is separated into its own domain, which is useful when tracing how shader fetch constants are packed versus ordinary MMIO registers.
