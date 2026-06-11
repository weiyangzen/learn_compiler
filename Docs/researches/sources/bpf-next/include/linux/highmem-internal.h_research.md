# Research: sources/bpf-next/include/linux/highmem-internal.h

Source group: `group-003761-805f7e474c15`
Grouped report: `Docs/researches/groups/group-003761-805f7e474c15_research.md`

## `sources/bpf-next/include/linux/highmem-internal.h`
- Purpose: internal implementation layer for highmem mapping APIs, with separate behavior for `CONFIG_KMAP_LOCAL` and `CONFIG_HIGHMEM`.
- Important symbols: low-level mapping hooks (`__kmap_local_*`, `kmap_high`, `kunmap_high`, `__kmap_to_page`), exported inline wrappers (`kmap`, `kunmap`, `kmap_local_page`, `kmap_atomic`, `kunmap_atomic`, `kunmap_local`), and helper accounting like `nr_free_highpages()`.
- Dependencies/integration: depends on page/folio primitives, preemption and pagefault control, architecture hooks from `asm/highmem.h`, and fixmap/pkmap address ranges.
- Risks: semantics vary sharply by config: highmem mappings may sleep, local mappings are stack-ordered, atomic mappings disable faults and preemption/migration. Mis-nesting `kunmap_local`/`kunmap_atomic` is explicitly invalid.
- Study notes: this is the mechanical core behind `highmem.h`; the key conceptual split is global long-lived `kmap()` versus CPU-local temporary `kmap_local_*()` and deprecated `kmap_atomic()`.
