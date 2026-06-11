# Research: sources/bpf-next/arch/powerpc/kvm/book3s_hv_rm_mmu.c

Source group: `group-000829-6baefab7be3b`
Grouped report: `Docs/researches/groups/group-000829-6baefab7be3b_research.md`

## `sources/bpf-next/arch/powerpc/kvm/book3s_hv_rm_mmu.c`
- Purpose: real-mode hash-MMU support: HPTE insertion/removal/protection/read/clear-ref/clear-mod, reverse-map maintenance, MMIO HPTE handling, real-mode page init hypercalls, and fault classification for HPTE misses/protection faults.
- Important symbols/configuration: `global_invalidates()` chooses `tlbie` vs `tlbiel`; revmap helpers (`kvmppc_add_revmap_chain`, `remove_revmap_chain`, `revmap_for_hpte`) connect HPTEs to memslot rmaps; `kvmppc_do_h_enter()` is the key HPT insert path; `kvmppc_hpte_hv_fault()` decides guest retry vs host assist vs MMIO emulation.
- Dependencies: hash MMU encodings, memslots/dirty bitmaps, host PTE walkers, POWER9 old/new HPTE format converters, TLB invalidation helpers, and per-vcpu MMIO HPTE cache.
- Integration role: implements the HPT-based guest ABI for non-radix guests directly in real mode, with later guest-exit code relying on saved `pgfault_*` fields and MMIO cache hints.
- Risks: heavy concurrency and hardware interaction. HPTE locking, rmap locking, delayed R/C-bit stabilization after invalidation, and `mmu_invalidate_seq` retry logic are easy to break. Real-mode paths also translate vmalloc addresses manually.
- Study notes: start with `kvmppc_do_h_enter()` and `kvmppc_do_h_remove()` to understand the lifecycle of an HPTE, then map how `kvmppc_hpte_hv_fault()` reuses revmap/MMIO metadata on faults.
