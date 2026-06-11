# Research: sources/bpf-next/drivers/gpu/drm/msm/registers/adreno/a6xx_descriptors.xml

Source group: `group-001725-2b8a779ddd48`
Grouped report: `Docs/researches/groups/group-001725-2b8a779ddd48_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/registers/adreno/a6xx_descriptors.xml`
- Purpose: register-description source for A6xx descriptor layouts, defining packed dword formats for texture samplers (`A6XX_TEX_SAMP`), texture/image descriptors (`A6XX_TEX_CONST`), and uniform buffers (`A6XX_UBO`).
- Important symbols/configuration: `A6XX_TEX_SAMP` models filter/clamp/aniso/LOD state across 4 dwords; `A6XX_TEX_CONST` is a 16-dword texture descriptor with tiling, format, swizzle, dimensions, pitch/layer sizes, base/flag addresses, planar metadata, and `varset="chip"` plus `variants="A7XX-"` on `MUTABLEEN`; `A6XX_UBO` is a 2-dword base+size descriptor with size expressed in vec4 units.
- Dependencies: imports `adreno_common.xml`, `adreno_pm4.xml`, and `a6xx_enums.xml`; many fields are typed against shared enums such as `a6xx_tex_filter`, `a6xx_format`, `a6xx_tex_type`, `a3xx_msaa_samples`, and `adreno_compare_func`.
- Integration role: this is the ABI-facing descriptor contract used by tooling/codegen to pack GPU-visible descriptors; it bridges common Adreno enums with A6xx-specific layout decisions like address shifting (`shr="5"`/`shr="12"`), fixed-point radices, and chip-variant fields.
- Risks: multiple intentional overlaps (`MIPLVLS` vs chroma midpoint flags, `PITCH` vs structured-buffer fields, `MIN_LOD_CLAMP` vs `PLANE_PITCH`), comments marking uncertainty (“no idea how many bits for real”, “probably for D3D structured UAVs”), and planar/flag-buffer dual use make automated consumers easy to get wrong.
- Study notes: pay attention to address alignment encoding (`BASE_LO`/`FLAG_LO` shifted by 5), mip/layer size units shifted by 12, and the difference between pre-border `SWAP` and post-border `SWIZ_*` called out in comments.
