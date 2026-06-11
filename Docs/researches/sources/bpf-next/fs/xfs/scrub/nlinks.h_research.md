# Research: sources/bpf-next/fs/xfs/scrub/nlinks.h

Source group: `group-003696-406b3f8e4490`
Grouped report: `Docs/researches/groups/group-003696-406b3f8e4490_research.md`

## `sources/bpf-next/fs/xfs/scrub/nlinks.h`
- Purpose: defines the in-core data structures shared by nlink scrub and repair.
- Important symbols: `struct xchk_nlink_ctrs` holds scrub context, sparse counter array, mutex, dual `xchk_iscan` cursors, dirent hook, orphanage adoption state, and reusable name buffer; `struct xchk_nlink` splits observations into `parents`, `backrefs`, `children`, plus state flags.
- Dependencies/integration: `xchk_nlink_total` computes effective link count as `parents + children + dot-for-linked-dir`, matching the collection model used in `nlinks.c` and repair logic in `nlinks_repair.c`.
- Risks/study notes: the model deliberately separates backrefs from link-count total, so directory consistency checks use `children == backrefs` in addition to `i_nlink` equality. Flags (`WRITTEN`, `COMPARE_SCANNED`, `DIRTY`) are important to avoid treating sparse-array zeroes as initialized records.
