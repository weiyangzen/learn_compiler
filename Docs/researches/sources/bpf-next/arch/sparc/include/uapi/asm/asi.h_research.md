# Research: sources/bpf-next/arch/sparc/include/uapi/asm/asi.h

Source group: `group-000887-c8f8e8cfa813`
Grouped report: `Docs/researches/groups/group-000887-c8f8e8cfa813_research.md`

## `sources/bpf-next/arch/sparc/include/uapi/asm/asi.h`
Purpose: master list of SPARC ASI values across sun4c/sun4m/V8/V9/sun4v/LEON/Niagara-era CPUs. Important symbols: hundreds of `ASI_*` constants used by inline asm and trap code for MMU, cache, interrupt, physical, and diagnostic access. Integration/risk/study: this is core binary-tooling/ABI material for low-level code; many names alias the same numeric ASI for different CPUs, so validity is CPU-generation-specific.
