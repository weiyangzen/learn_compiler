# Research: sources/bpf-next/mm/mincore.c

Source group: `group-004010-00b5d8cef276`
Grouped report: `Docs/researches/groups/group-004010-00b5d8cef276_research.md`

## `sources/bpf-next/mm/mincore.c`
- **Purpose:** Implements `mincore(2)`, reporting whether each page in a user virtual range is currently resident or effectively available from page cache/swap cache.
- **Important symbols/configuration:** `mincore_page()`, `mincore_swap()`, `mincore_pte_range()`, `do_mincore()`, `SYSCALL_DEFINE3(mincore)`. Hugepage handling is in `mincore_hugetlb()` under `CONFIG_HUGETLB_PAGE`.
- **Dependencies:** Relies on page-table walking (`walk_page_range`), filemap lookups, shmem/swapcache helpers, hugepage PTE locking, marker/swap-entry decoding via `softleaf_*`, and user copy helpers.
- **Integration role:** Bridges VMA/page-table state with page cache state. For present PTEs it reports residency directly; for unmapped file-backed ranges it falls back to page-cache inspection; for shmem swap-backed entries it checks swap cache and swapin-error semantics.
- **Notable behavior:** `can_do_mincore()` intentionally restricts exact page-cache disclosure for non-anonymous file mappings unless the caller owns or could write the file; otherwise the kernel returns all ones for that VMA span to avoid a page-cache side channel. Unmapped file-backed ranges still use `mincore_page()` to report cache residency.
- **Risks:** Residency is inherently racy and stale by the time it reaches userspace. The security masking in `can_do_mincore()` is easy to overlook and changes user-visible semantics. Marker and swap-entry handling matters: not all non-present entries mean “not resident.”
- **Study notes:** Follow the walk in this order: huge PMD fast path, normal PTE path, then `__mincore_unmapped_range()`/`mincore_page()` fallback. The syscall itself is mostly chunking and argument validation around a one-page temporary kernel buffer.
