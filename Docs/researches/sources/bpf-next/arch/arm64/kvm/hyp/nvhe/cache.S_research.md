# Research: sources/bpf-next/arch/arm64/kvm/hyp/nvhe/cache.S

Source group: `group-000736-c545959091e0`
Grouped report: `Docs/researches/groups/group-000736-c545959091e0_research.md`

## `sources/bpf-next/arch/arm64/kvm/hyp/nvhe/cache.S`
- Purpose: nVHE cache maintenance entry points, copied from core arm64 MM code.
- Important symbols/config:
  `__pi_dcache_clean_inval_poc` / alias `dcache_clean_inval_poc`, `__pi_icache_inval_pou` / alias `icache_inval_pou`.
- Dependencies/integration:
  uses cache-line macros and `ARM64_HAS_CACHE_DIC` alternative patching.
- Risks:
  low-level maintenance helpers; misuse would affect instruction/data coherency.
- Study notes:
  intentionally minimal wrapper layer.
