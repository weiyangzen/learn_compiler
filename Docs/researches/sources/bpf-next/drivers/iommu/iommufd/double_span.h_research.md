# Research: sources/bpf-next/drivers/iommu/iommufd/double_span.h

Source group: `group-002052-122346127dc6`
Grouped report: `Docs/researches/groups/group-002052-122346127dc6_research.md`

## `sources/bpf-next/drivers/iommu/iommufd/double_span.h`
- Purpose: declares an iterator that walks the union of two interval trees and reports holes plus “used” spans with priority for tree 0.
- Key symbols: `struct interval_tree_double_span_iter`, `interval_tree_double_span_iter_first()`, `..._next()`, `..._update()`, and `interval_tree_for_each_double_span`.
- Dependencies: built on `linux/interval_tree.h` and the kernel’s `interval_tree_span_iter`.
- Integration role: `io_pagetable.c` uses this to find allocatable IOVA holes while simultaneously excluding reserved ranges and already-mapped areas.
- Risks/study notes: semantics are greedy and priority-based, so callers must interpret `is_used` carefully; this header exposes API only, not the implementation.
