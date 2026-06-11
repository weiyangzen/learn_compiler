# Research: sources/bpf-next/include/linux/pgtable.h

Source group: `group-003798-74f91a17cb5f`
Grouped report: `Docs/researches/groups/group-003798-74f91a17cb5f_research.md`

## `sources/bpf-next/include/linux/pgtable.h`
- Purpose: generic Linux MM page-table API layer. It defines architecture-neutral helpers, fallback implementations, and contracts for page-table walking, entry updates, TLB interaction, huge mappings, soft-dirty, PFN mapping, zero page, and page-table batching.
- Important symbols/config: `PMD_ORDER`/`PUD_ORDER`; index/walk helpers like `pte_index()`, `pmd_offset()`, `pgd_offset()`; batch APIs such as `set_ptes()`, `clear_ptes()`, `modify_prot_*_ptes()`; lazy MMU APIs gated by `CONFIG_ARCH_HAS_LAZY_MMU_MODE`; THP/huge helpers under `CONFIG_TRANSPARENT_HUGEPAGE`; numerous `__HAVE_ARCH_*` override points and `BUILD_BUG()` stubs.
- Dependencies/integration: depends heavily on `asm/pgtable.h` for types and arch primitives (`pte_t`, `set_pte()`, `pmd_*`, `pgprot_*`, TLB flush helpers). Generic MM, rmap, GUP, vmalloc/ioremap, swap, and page-table checking code consume these helpers.
- Risks: correctness depends on subtle locking/context rules called out in comments: page-table lock ownership, `rcu_read_unlock()` in `pte_unmap()`, interrupt-context restrictions for lazy MMU mode, and atomicity assumptions for lockless readers. Many fallbacks silently no-op or return defaults unless the arch overrides them, so missing arch support can compile but misbehave semantically.
- Study notes: read this as a contract file, not an implementation file. The repeated pattern is “generic fallback unless arch defines stronger semantics”; the key learning axis is which helpers are safe for batching, huge mappings, and lockless access.
