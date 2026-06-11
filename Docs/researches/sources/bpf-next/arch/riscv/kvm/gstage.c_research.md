# Research: sources/bpf-next/arch/riscv/kvm/gstage.c

Source group: `group-000860-0232aa94ca88`
Grouped report: `Docs/researches/groups/group-000860-0232aa94ca88_research.md`

## `sources/bpf-next/arch/riscv/kvm/gstage.c`
- Purpose: generic RISC-V G-stage page-table walker/updater for KVM, including leaf lookup, mapping, huge-page splitting, unmapping, write-protection, and mode detection.
- Important symbols: `kvm_riscv_gstage_max_pgd_levels` is runtime-detected; `gstage_pte_index()` and `gstage_pte_page_vaddr()` are the basic walker helpers; `gstage_tlb_flush()` issues appropriate GVMA fences.
- Mapping logic: `kvm_riscv_gstage_map_page()` picks a level from page size, handles existing mappings, splits huge mappings when dirty logging requires 4K granularity, and updates permissions without remapping when PFN is unchanged.
- Structural ops: `kvm_riscv_gstage_set_pte()` allocates intermediate tables from `kvm_mmu_memory_cache`; `kvm_riscv_gstage_split_huge()` materializes child entries from a huge PTE; `kvm_riscv_gstage_op_pte()` recursively clears or write-protects mappings.
- Dependencies: uses architecture paging macros, HFENCE helpers from `tlb.c`, and KVM MMU memory caches.
- Integration role: central page-table engine used by `mmu.c` for GPA fault mapping, IO remap, dirty logging, and teardown.
- Risks/study notes: huge-page recovery is intentionally deferred when dirty logging is disabled; recursive clear frees child page tables with `put_page()` after zeroing parents; mode detection in `kvm_riscv_gstage_mode_detect()` relies on probing `HGATP` modes and requires non-`OFF` support.
