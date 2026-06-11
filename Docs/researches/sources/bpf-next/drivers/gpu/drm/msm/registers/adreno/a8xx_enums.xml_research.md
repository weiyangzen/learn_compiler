# Research: sources/bpf-next/drivers/gpu/drm/msm/registers/adreno/a8xx_enums.xml

Source group: `group-001725-2b8a779ddd48`
Grouped report: `Docs/researches/groups/group-001725-2b8a779ddd48_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/registers/adreno/a8xx_enums.xml`
- Purpose: A8xx symbolic ID catalog for state types, state locations, clusters, debug bus taps, uSPTP IDs, and A8xx-specific texture swizzles.
- Important symbols/configuration: `a8xx_statetype_id` is extensive and extends A7xx-style state naming with new entries such as descriptor-remap/slice metadata and additional SP/HLSQ spaces; `a8xx_cluster` splits FE into `FE_US` and `FE_S`; `a8xx_debugbus_id` is much larger and explicitly models multiple slices (`GC_S_0/1/2`) and US/S domains; `a8xx_tex_swiz` changes swizzle encoding semantics relative to A6xx.
- Dependencies: imports common Adreno XML; consumed directly by `a8xx_descriptors.xml` for swizzle typing.
- Integration role: encodes A8xx’s wider multi-slice/multi-domain architecture and new state-loader/debug routing contracts, enabling generated definitions to target newer hardware without hardcoded integers.
- Risks: the ID space is highly structured but sparse; names embed topology (`US`, `S`, slice numbers, block instance numbers), so misuse or cross-generation substitution would be easy. `a8xx_tex_swiz` is not value-compatible with `a6xx_tex_swiz`, despite superficially similar names.
- Study notes: this file is best read as an architecture map. The debugbus table especially shows A8xx’s split between unsliced (`US`) and per-slice (`S_n`) subsystems and the much more granular instrumentation exposure.
