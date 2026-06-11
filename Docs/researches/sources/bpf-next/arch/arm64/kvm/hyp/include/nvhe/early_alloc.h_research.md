# Research: sources/bpf-next/arch/arm64/kvm/hyp/include/nvhe/early_alloc.h

Source group: `group-000736-c545959091e0`
Grouped report: `Docs/researches/groups/group-000736-c545959091e0_research.md`

## `sources/bpf-next/arch/arm64/kvm/hyp/include/nvhe/early_alloc.h`
- Purpose: API for the early hyp allocator used before full page-pool setup.
- Important symbols/config:
  `hyp_early_alloc_init()`, `hyp_early_alloc_nr_used_pages()`, `hyp_early_alloc_page()`, `hyp_early_alloc_contig()`, `hyp_early_alloc_mm_ops`.
- Dependencies/integration:
  feeds early page-table construction and other EL2 bootstrap allocations.
- Risks:
  allocator is simple bump-only; no free path, so consumers must use it only during bootstrap.
- Study notes:
  implementation is in `nvhe/early_alloc.c`.
