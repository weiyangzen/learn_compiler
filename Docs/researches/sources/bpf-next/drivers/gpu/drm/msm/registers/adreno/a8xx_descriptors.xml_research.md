# Research: sources/bpf-next/drivers/gpu/drm/msm/registers/adreno/a8xx_descriptors.xml

Source group: `group-001725-2b8a779ddd48`
Grouped report: `Docs/researches/groups/group-001725-2b8a779ddd48_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/registers/adreno/a8xx_descriptors.xml`
- Purpose: A8xx descriptor layout source for sampler state and a reworked texture memory-object descriptor.
- Important symbols/configuration: `A8XX_TEX_SAMP` is still 4 dwords but repositions fields relative to A6xx, adding `MIPMAPING_DIS` and `MSAA_BOX_FILTERING`; `A8XX_TEX_MEMOBJ` replaces the A6xx monolithic texture constant layout with a 16-dword memobj structure that separates base/type/depth, dimensions, format/swizzle, tiling, pitches, mip levels, flag/UV/V-plane addresses, and per-generation features like `PRT_EN`, `CORNER_BASED_EN`, and `GMEM_FULL_SURF`.
- Dependencies: imports `adreno_common.xml`, `adreno_pm4.xml`, `a6xx_enums.xml`, and `a8xx_enums.xml`; notably still reuses many A6xx enums (`a6xx_tex_type`, `a6xx_format`, `a6xx_tile_mode`, sampler enums) while taking A8xx-specific swizzle from `a8xx_tex_swiz`.
- Integration role: documents an ABI/layout transition from A6xx descriptors to A8xx memobjs while preserving some shared enum spaces, which is important for code generators and any driver path that emits descriptors across generations.
- Risks: many fields intentionally overlap between single-plane and multiplanar interpretations (`FLAG_*` vs `BASE_U_*`, `BASE_V_*`, `UV_PITCH`, UV offsets); one field name appears misspelled (`MIN_ARRAY_SLIZE_OFFSET`), and comments still indicate uncertainty (`ASO_UNIT` “4KB or 32B ?”), so consumers should treat source text as authoritative but not fully self-explaining.
- Study notes: compare dword-by-dword against `A6XX_TEX_CONST`; A8xx pulls some sampler concerns out, renames pitch/layer concepts, and uses different address alignment (`shr="6"` instead of `shr="5"` in several places).
