# Research: sources/bpf-next/fs/xfs/scrub/fsb_bitmap.h

Source group: `group-003695-84b948d92cb3`
Grouped report: `Docs/researches/groups/group-003695-84b948d92cb3_research.md`

## `sources/bpf-next/fs/xfs/scrub/fsb_bitmap.h`
- Purpose: thin type-safe wrapper around `xbitmap64` for `xfs_fsblock_t` ranges.
- Important symbols: `struct xfsb_bitmap`, `xfsb_bitmap_init`, `destroy`, `set`, `walk`.
- Dependencies/integration: delegates all storage and traversal behavior to generic `xbitmap64`; useful in scrub/repair code that wants compile-time distinction between fsblocks and plain `u64`.
- Risks/study notes: no local validation beyond wrapper typing; semantics and failure modes are inherited entirely from `xbitmap64`.
