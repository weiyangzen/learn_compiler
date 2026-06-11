# Research: sources/bpf-next/fs/xfs/scrub/agino_bitmap.h

Source group: `group-003693-60bb3fdb445b`
Grouped report: `Docs/researches/groups/group-003693-60bb3fdb445b_research.md`

## `sources/bpf-next/fs/xfs/scrub/agino_bitmap.h`

Purpose: Thin type-safe wrapper around `xbitmap32` for per-AG inode numbers (`xfs_agino_t`).

Important symbols/configuration:
- `struct xagino_bitmap` contains one `struct xbitmap32`.
- Inline wrappers: `xagino_bitmap_init`, `destroy`, `clear`, `set`, `test`, `walk`.

Dependencies/integration:
- Depends entirely on `xbitmap32_*` APIs from `bitmap.[ch]`.
- Used by AGI repair code to track unlinked inode sets and unresolved bucket members.

Risks:
- No extra validation beyond type narrowing; misuse inherits `xbitmap32` semantics and limits.
- Since everything is inline, correctness depends on included `xbitmap32` behavior.

Study notes:
- This header exists to make AGI repair code clearer and reduce accidental mixing of inode-number and block-number bitmaps.
