# Research: sources/bpf-next/arch/powerpc/mm/pageattr.c

Source group: `group-000837-0ea76ff4b244`
Grouped report: `Docs/researches/groups/group-000837-0ea76ff4b244_research.md`

## `sources/bpf-next/arch/powerpc/mm/pageattr.c`
Generic PowerPC page-attribute update helpers used by `set_memory_*` APIs. `change_page_attr()` atomically adjusts PTE permission/presence bits, emits `ptesync` for radix, and flushes the affected kernel TLB range; `change_memory_attr()` validates address class and applies the callback over an existing page range. `__kernel_map_pages()` wires debug-pagealloc/KFENCE page presence toggles into the same infrastructure or hash-specific helpers.

Dependencies are `pte_update()`, `apply_to_existing_page_range()`, architecture page bit definitions, and `flush_tlb_kernel_range()`. Integration role is the generic post-boot permission toggling layer used by rodata/NX/debug features. Risks: only existing mappings are handled, huge vmalloc areas are rejected, and hash Book3S linear mappings are intentionally unsupported here.
