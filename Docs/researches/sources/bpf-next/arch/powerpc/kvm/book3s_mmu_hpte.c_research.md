# Research: sources/bpf-next/arch/powerpc/kvm/book3s_mmu_hpte.c

Source group: `group-000830-7a5e12d9ff3d`
Grouped report: `Docs/researches/groups/group-000830-7a5e12d9ff3d_research.md`

## `sources/bpf-next/arch/powerpc/kvm/book3s_mmu_hpte.c`
- Purpose: software cache and invalidation index for PR-mode HPTE-backed shadow mappings.
- Important symbols/config: hash helpers for EA/VP variants, `kvmppc_mmu_hpte_cache_map()`, `invalidate_pte()`, flush entry points (`kvmppc_mmu_pte_flush`, `_vflush`, `_pflush`), and slab cache lifecycle `kvmppc_mmu_hpte_sysinit/sysexit`.
- Dependencies/integration: each `struct hpte_cache` is inserted into multiple RCU hlist indices owned by `struct kvmppc_vcpu_book3s`; invalidation delegates to `kvmppc_mmu_invalidate_pte()`. 64-bit builds add the 64K VP hash.
- Risks: multi-index membership means every invalidate must delete from all lists consistently. It mixes RCU traversal with spinlocked mutation and deferred `kfree_rcu`, so double-invalidate or stale unhashed state would be dangerous.
- Study notes: the cache limit `HPTEG_CACHE_NUM` triggers full flush rather than eviction. This is a lookup/invalidation accelerator, not the guest-visible HPT implementation itself.
