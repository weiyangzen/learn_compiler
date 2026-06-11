# Research: sources/bpf-next/fs/xfs/scrub/ino_bitmap.h

Source group: `group-003695-84b948d92cb3`
Grouped report: `Docs/researches/groups/group-003695-84b948d92cb3_research.md`

## `sources/bpf-next/fs/xfs/scrub/ino_bitmap.h`
- Purpose: type-safe inode-number bitmap wrapper over `xbitmap64`.
- Important symbols: `struct xino_bitmap`, `xino_bitmap_init`, `destroy`, `set`, `test`.
- Dependencies/integration: intended for scrub code tracking individual `xfs_ino_t` values rather than block ranges.
- Risks/study notes: only single-inode granularity is exposed here; no local walk API.
