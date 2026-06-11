# Research: sources/bpf-next/arch/arm/mm/cache-fa.S

Source group: `group-000713-a87269b3b489`
Grouped report: `Docs/researches/groups/group-000713-a87269b3b489_research.md`

## `sources/bpf-next/arch/arm/mm/cache-fa.S`
Faraday FA52x/FA62x cache backend implementing icache, whole-cache, range, coherency, and DMA maintenance via CP15 operations, with configurable cache size for `CONFIG_ARCH_GEMINI`. Key symbols are the `fa_*` routines, `CACHE_DLINESIZE`, `CACHE_DSIZE`, `CACHE_DLIMIT`, and the use of `VM_EXEC` to decide when icache/BTB/prefetch flushes are needed. It integrates as the `CPU_CACHE_FA`/`CPU_COPY_FA`-adjacent backend chosen for FA526-class processors. Risk/study note: constants are partly heuristic (`CACHE_DLIMIT` comment says estimate), so performance and whole-cache vs range thresholds may be approximate rather than silicon-tuned.
