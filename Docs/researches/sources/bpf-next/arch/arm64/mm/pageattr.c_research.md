# Research: sources/bpf-next/arch/arm64/mm/pageattr.c

Source group: `group-000743-32f37d6acb95`
Grouped report: `Docs/researches/groups/group-000743-32f37d6acb95_research.md`

## `sources/bpf-next/arch/arm64/mm/pageattr.c`
- Purpose: runtime permission/validity changes for kernel mappings and selected direct-map pages, including Realm shared/protected state transitions.
- Important symbols/config: `change_memory_common()`, `set_memory_ro/rw/x/nx/valid()`, `set_direct_map_*_noflush()`, `kernel_page_present()`, `rodata_full`, `can_set_direct_map()`, and Realm-facing `realm_register_memory_enc_ops()`. Walk callbacks `pageattr_*_entry()` mutate existing leaf entries only.
- Dependencies/integration: depends on `split_kernel_leaf_mapping()` and lockless kernel page-table walks from `mmu.c`, plus TLB flush helpers and `find_vm_area()` constraints for vmalloc-only updates. The memory-encryption registration path ties into `mem_encrypt.c`.
- Risks/study notes: vmalloc permission changes intentionally reject `VM_ALLOW_HUGE_VMAP` regions to avoid live splitting surprises. Realm transitions deliberately invalidate mappings before calling RSI shared/protected operations, which is critical to avoid stale TLBs or external aborts.
