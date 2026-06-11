# Research: sources/bpf-next/drivers/gpu/drm/msm/registers/adreno/a6xx_enums.xml

Source group: `group-001725-2b8a779ddd48`
Grouped report: `Docs/researches/groups/group-001725-2b8a779ddd48_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/registers/adreno/a6xx_enums.xml`
- Purpose: A6xx enum catalog for formats, texture/sampler state, shader/debug identifiers, depth/z behavior, tessellation, and a few inline bitsets.
- Important symbols/configuration: `a6xx_format` is the largest table and covers unorm/snorm/int/float, packed YUV/multiplanar, compressed formats, depth/stencil aliases, and an internal sentinel `FMT6_NONE`; other core enums are `a6xx_tex_type`, `a6xx_tex_filter`, `a6xx_tex_clamp`, `a6xx_tex_swiz`, `a6xx_reduction_mode`, `a6xx_fast_border_color`, `a6xx_shader_id`, and `a6xx_debugbus_id`.
- Dependencies: imports common Adreno XML only; this file is then consumed by descriptor/register XML such as `a6xx_descriptors.xml` and later A8xx descriptor files.
- Integration role: supplies the symbolic vocabulary for generated headers/packers so descriptor fields and debug/perf plumbing can be expressed symbolically instead of raw integers.
- Risks: several entries are explicitly speculative or internal-only (`FMT6_NONE`, `A6XX_INVALID_ZTEST`, comments around `a6xx_2d_ifmt` and `A6XX_TEX_IMG_BUFFER`), so downstream code must distinguish true hardware values from driver metadata; format aliases for planar/YUV surfaces are noted as not layout-compatible with nominally similar scalar formats.
- Study notes: the file mixes pure hardware enums with driver conventions; when reading consumers, check comments for semantic traps like early-z/late-z constraints and A7xx-only texture buffer behavior carried in shared enums.
