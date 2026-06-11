# Research: sources/bpf-next/arch/arm64/kvm/hyp/pgtable.c

Source group: `group-000738-71a774e448f6`
Grouped report: `Docs/researches/groups/group-000738-71a774e448f6_research.md`

## `sources/bpf-next/arch/arm64/kvm/hyp/pgtable.c`
- Purpose: core EL2 page-table implementation for two domains: hyp stage-1 mappings and guest stage-2 mappings. It provides generic walkers, mapping/unmapping, permission updates, split/merge helpers, destroy paths, and VTCR/TLB support glue.
- Important symbols: `kvm_pgtable_walk()` and `__kvm_pgtable_walk()` drive recursive traversal; `kvm_pte_table()`, `kvm_init_table_pte()`, `kvm_init_valid_leaf_pte()` encode entry semantics; `hyp_set_prot_attr()`/`stage2_set_prot_attr()` translate abstract `enum kvm_pgtable_prot` into ARM64 PTE bits; `stage2_try_break_pte()` and `stage2_make_pte()` implement break-before-make with optional TLBI and refcount updates.
- Stage-1/hyp role: `kvm_pgtable_hyp_map()`, `kvm_pgtable_hyp_unmap()`, `kvm_pgtable_hyp_init()`, `kvm_pgtable_hyp_destroy()` manage EL2 private mappings, with explicit `dsb/isb`, `__tlbi_level()`, and page refcounting through `mm_ops`.
- Stage-2 role: `kvm_pgtable_stage2_map()`, `..._annotate()`, `..._unmap()`, `..._wrprotect()`, `..._mkyoung()`, `..._test_clear_young()`, `..._relax_perms()`, `..._flush()`, `..._split()` cover guest IPA mappings, invalid PTE annotations, dirty logging, AF aging, permission relaxation, cache maintenance, and block splitting.
- Dependencies/config: relies on `asm/kvm_pgtable.h`, `asm/stage2_pgtable.h`, many ARM64 feature probes (`kvm_lpa2_is_enabled()`, `cpus_have_final_cap()`, `system_supports_tlb_range()`), hypercall TLB flush entry points, and callback-driven memory management via `struct kvm_pgtable_mm_ops`.
- Integration role: this is the substrate used by higher-level MMU code for both host-owned EL2 mappings and VM stage-2 mappings. The `mm_ops` abstraction is the seam between generic walker logic and host/pKVM alloc/free/cache/TLB policy.
- Risks: correctness depends on strict BBM ordering, precise refcount accounting for table pages and annotated invalid PTEs, and optional CMO/TLBI skipping flags being used only in safe contexts. Shared-walk CAS paths return `-EAGAIN` heavily; callers must handle retry semantics correctly.
- Study notes: follow the walker callback modes first (`LEAF`, `TABLE_PRE`, `TABLE_POST`), then trace one map path and one unmap path. The stage-2 code distinguishes “software-bit-only” updates from full BBM replacement, which is central to performance and race handling.
