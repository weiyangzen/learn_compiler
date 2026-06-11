# Research: sources/bpf-next/arch/riscv/kvm/mmu.c

Source group: `group-000860-0232aa94ca88`
Grouped report: `Docs/researches/groups/group-000860-0232aa94ca88_research.md`

## `sources/bpf-next/arch/riscv/kvm/mmu.c`
- Purpose: higher-level MMU integration on top of `gstage.c`, covering guest memory faults, IO remap/unmap, dirty logging, memslot validation, aging, and HGATP programming.
- Important symbols: `kvm_riscv_mmu_ioremap()` builds noncached G-stage mappings page-by-page; `kvm_riscv_mmu_map()` is the main fault path from HVA to G-stage PTE.
- Fault mapping flow: validates VMA/page size, snapshots `mmu_invalidate_seq`, resolves PFNs via `__kvm_faultin_pfn()`, optionally upgrades to THP-sized mappings, and installs writable or read-only G-stage entries depending on dirty logging and write access.
- Dirty logging: `mmu_wp_memory_region()` and `kvm_arch_mmu_enable_log_dirty_pt_masked()` write-protect mapped ranges; `kvm_arch_commit_memory_region()` applies that after memslot updates.
- Memslot validation: `kvm_arch_prepare_memory_region()` rejects GPA ranges beyond G-stage address space, rejects writable mappings atop read-only VMAs, and forbids dirty logging for `VM_PFNMAP` IO regions.
- Dependencies: `gstage.c`, host VMA/page-table inspection helpers, KVM MMU cache, and TLB flush helpers.
- Integration role: sits between KVM fault handling in `vcpu_exit.c` and low-level G-stage page-table operations.
- Risks/study notes: `kvm_unmap_gfn_range()` may run with or without taking `mmu_lock`; THP promotion only occurs when HVA/GPA alignment and memslot boundaries make PMD mappings safe.
