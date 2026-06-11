# Research: sources/bpf-next/arch/s390/kvm/dat.c

Source group: `group-000870-29e81e8cca0e`
Grouped report: `Docs/researches/groups/group-000870-29e81e8cca0e_research.md`

## `sources/bpf-next/arch/s390/kvm/dat.c`
- s390 KVM guest-address-space mapping engine: allocates and walks guest DAT tables, manages large-page splitting, hole/token entries, storage keys/PGSTEs, CMMA state, prefix notifications, and age/reference tracking.
- Memory-cache helpers (`kvm_s390_mmu_cache_topup`, `dat_alloc_*`) avoid allocation under hot paths. `dat_set_asce_limit()` grows/shrinks guest ASCE levels by wrapping/unwrapping CRST tables.
- `dat_entry_walk()` is the central walker: navigates ASCE->CRST->PMD->PTE with flags controlling hole handling, allocation, splitting, leaf return, and skey usage. `_dat_walk_gfn_range()` generalizes range walks with callback ops.
- Update paths use atomic CRSTE/PMD exchange helpers (`dat_crstep_xchg_atomic`, `dat_ptep_xchg`) to avoid invalid intermediate states, especially around prefix areas and storage-key preservation.
- Higher-level services include storage-key get/set/reset, slot/token insertion, PT value access, young-bit testing, prefix-notification setting, ESSA/CMMA state operations, and CMMA import/export.
- Risks/study notes: this file is concurrency- and ABI-heavy. Key study points are PGSTE locking, large-page split semantics, hole/token encoding, and which functions require `kvm->mmu_lock` or extra folio/page references.
