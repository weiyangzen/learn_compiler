# Research: sources/bpf-next/kernel/bpf/arena.c

Source group: `group-003898-fd943bc7291b`
Grouped report: `Docs/researches/groups/group-003898-fd943bc7291b_research.md`

## `sources/bpf-next/kernel/bpf/arena.c`
- Purpose: implements `BPF_MAP_TYPE_ARENA`, a sparse shared-memory arena bridging BPF programs and user mappings with kernel vmalloc backing.
- Important symbols: `struct bpf_arena`; `arena_map_ops`; VM hooks `arena_vm_fault()`, `arena_map_mmap()`, `arena_get_unmapped_area()`; allocation/free helpers `arena_alloc_pages()`, `arena_free_pages()`, `arena_reserve_pages()`; exported kfuncs `bpf_arena_alloc_pages`, `bpf_arena_free_pages`, `bpf_arena_reserve_pages`.
- Addressing model: kernel accesses use `kern_vm_start + low32(user_ptr)` with a 4 GiB window plus guard region (`KERN_VM_SZ`, `GUARD_SZ`), so user VMAs must stay within one 32-bit address band.
- Dependencies: BPF map core, vmalloc/page-table helpers, `range_tree` free-space tracking, memcg accounting, VM fault/mmap APIs, deferred free via `irq_work` and `work_struct`.
- Integration role: map type plus BTF kfunc provider; JITs can generate direct arena memory accesses, and user space mmaps the same logical region.
- Risks: locking is subtle (`rqspinlock_t` for range/PTE manipulation, `mutex` for VMA list); non-sleepable frees can intentionally defer or even leak inaccessible pages on allocation failure; correctness depends on synchronized PTE clearing, TLB flushes, and `zap_vma_range()` across all mapped VMAs.
- Study notes: focus on three planes separately: virtual-address translation, free-space tracking via `range_tree`, and dual-mapping lifecycle between kernel PTEs and user VMAs.
