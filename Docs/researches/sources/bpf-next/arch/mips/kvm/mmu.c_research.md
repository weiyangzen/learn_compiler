# Research: sources/bpf-next/arch/mips/kvm/mmu.c

Source group: `group-000790-b869ddd318a1`
Grouped report: `Docs/researches/groups/group-000790-b869ddd318a1_research.md`

## `sources/bpf-next/arch/mips/kvm/mmu.c`
- Purpose: guest-physical-address page-table management for KVM/MIPS, including allocation, walking, mapping, flushing, dirty logging, aging, and VCPU load/put hooks related to timer migration.
- Important symbols/config: `kvm_pgd_alloc()`, `kvm_mips_flush_gpa_pt()`, `kvm_mips_mkclean_gpa_pt()`, `kvm_arch_mmu_enable_log_dirty_pt_masked()`, `kvm_unmap_gfn_range()`, `kvm_age_gfn()`, `_kvm_mips_map_page_fast()`, `kvm_mips_map_page()`, `kvm_mips_handle_vz_root_tlb_fault()`, `kvm_arch_vcpu_load()/put()`.
- Dependencies/integration: uses generic Linux page-table levels/types, KVM MMU memory cache, `kvm_faultin_pfn()`, KVM dirty logging helpers, and VZ root-TLB invalidation from `tlb.c`.
- Risks/study notes: correctness depends on `mmu_lock` + SRCU + `mmu_invalidate_seq` ordering around PFN fault-in. The fast path mutates young/dirty bits in place; the slow path creates GPA mappings with host PFNs. Page-table freeing logic assumes full-subtree invalidation ranges.
