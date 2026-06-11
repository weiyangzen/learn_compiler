# Research: sources/bpf-next/arch/arm64/include/asm/stage2_pgtable.h

Source group: `group-000729-8d3c872ce2cd`
Grouped report: `Docs/researches/groups/group-000729-8d3c872ce2cd_research.md`

## `sources/bpf-next/arch/arm64/include/asm/stage2_pgtable.h`
Purpose: stage-2/KVM page-table sizing helpers. It encodes the “IPA bits minus 4” rule due to entry-level table concatenation, derives `kvm_stage2_levels()`, and defines `kvm_mmu_cache_min_pages()` as `levels - 1` because the entry level is preallocated. Risk: these formulas are architectural assumptions; breaking them mis-sizes stage-2 allocators.
