# Research: sources/bpf-next/arch/loongarch/kvm/mmu.c

Source group: `group-000750-6755fb810f45`
Grouped report: `Docs/researches/groups/group-000750-6755fb810f45_research.md`

## `sources/bpf-next/arch/loongarch/kvm/mmu.c`
- Implements the guest-physical-to-host-physical shadow MMU: page-table allocation/walking, dirty/young tracking, range invalidation, hugepage decisions, and GPA fault handling.
- Core walkers are `kvm_ptw_top/dir/leaf()` driven by `kvm_ptw_ctx`; operations include `kvm_mkold_pte`, `kvm_mkclean_pte`, and `kvm_flush_pte`. `kvm_populate_gpa()` creates intermediate tables from the MMU cache.
- `kvm_map_page_fast()` handles the fast path for existing mappings by only updating young/dirty bits; `kvm_map_page()` is the slow path that faults in host PFNs, decides hugepage eligibility, possibly splits huge mappings, and installs new PTEs.
- Memory-region hooks (`kvm_arch_prepare_memory_region()`, `commit_memory_region()`, `flush_shadow_*()`) integrate with KVM memslot management and dirty logging.
- Risks/study notes: hugepage use is constrained both by host mapping level and GPA/HVA alignment; correctness around `mmu_invalidate_seq`/`mmu_invalidate_retry_gfn()` is central to avoiding races with host MMU invalidations; TLB flush requests are deferred via vCPU requests in some cases.
