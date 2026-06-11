# Research: sources/bpf-next/arch/arm64/kvm/hyp/nvhe/early_alloc.c

Source group: `group-000736-c545959091e0`
Grouped report: `Docs/researches/groups/group-000736-c545959091e0_research.md`

## `sources/bpf-next/arch/arm64/kvm/hyp/nvhe/early_alloc.c`
- Purpose: simple bump allocator implementation for early EL2 bootstrap memory.
- Important symbols/config:
  globals `base`, `end`, `cur`, `hyp_physvirt_offset`, and `hyp_early_alloc_mm_ops`;
  functions `hyp_early_alloc_init()`, `hyp_early_alloc_contig()`, `hyp_early_alloc_page()`, `hyp_early_alloc_nr_used_pages()`.
- Dependencies/integration:
  populates `kvm_pgtable_mm_ops` callbacks with bootstrap allocator and phys/virt converters; used before general hyp pool setup.
- Risks:
  no concurrency control, freeing, or reclamation; only safe during single-threaded early init.
- Study notes:
  zeroes allocations eagerly and treats zero-page request as `NULL`.
