# Research: sources/bpf-next/arch/arm64/kvm/hyp/include/nvhe/gfp.h

Source group: `group-000736-c545959091e0`
Grouped report: `Docs/researches/groups/group-000736-c545959091e0_research.md`

## `sources/bpf-next/arch/arm64/kvm/hyp/include/nvhe/gfp.h`
- Purpose: buddy-like page-pool interface for hyp memory allocation.
- Important symbols/config:
  `struct hyp_pool`, `hyp_alloc_pages()`, `hyp_split_page()`, `hyp_get_page()`, `hyp_put_page()`, `hyp_pool_init()`, `HYP_NO_ORDER`.
- Dependencies/integration:
  builds atop `nvhe/memory.h` page metadata and `nvhe/spinlock.h`; pool tracks free lists per order within a physical range.
- Risks:
  lock protects both freelists and hyp-page metadata because EL2 lacks a richer atomic API; callers must respect that ownership model.
- Study notes:
  this is the general allocator API after bootstrap, unlike `early_alloc`.
