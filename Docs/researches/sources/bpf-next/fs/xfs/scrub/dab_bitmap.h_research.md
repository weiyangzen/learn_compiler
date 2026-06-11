# Research: sources/bpf-next/fs/xfs/scrub/dab_bitmap.h

Source group: `group-003694-74f3843ffcff`
Grouped report: `Docs/researches/groups/group-003694-74f3843ffcff_research.md`

## `sources/bpf-next/fs/xfs/scrub/dab_bitmap.h`
- Purpose: thin type-safe wrapper around `xbitmap32` for directory/attribute block numbers (`xfs_dablk_t`).
- Key symbols: `struct xdab_bitmap`, `xdab_bitmap_init`, `xdab_bitmap_destroy`, `xdab_bitmap_set`, and `xdab_bitmap_test`.
- Dependencies: relies entirely on lower-level `xbitmap32_*` helpers and the `xfs_dablk_t` / `xfs_extlen_t` types.
- Integration role: provides scrub/repair code a strongly named bitmap type for DA block space without changing underlying storage mechanics.
- Risks/study notes: there is no custom logic here; behavior and limits come directly from `xbitmap32`, so any semantic assumptions must be validated in that lower layer.
