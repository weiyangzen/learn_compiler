# Research: sources/bpf-next/fs/xfs/scrub/off_bitmap.h

Source group: `group-003696-406b3f8e4490`
Grouped report: `Docs/researches/groups/group-003696-406b3f8e4490_research.md`

## `sources/bpf-next/fs/xfs/scrub/off_bitmap.h`
- Purpose: thin typed wrapper around `xbitmap64` for file offsets (`xfs_fileoff_t` / `xfs_filblks_t`).
- Important symbols: `struct xoff_bitmap` and inline wrappers `xoff_bitmap_init`, `destroy`, `set`, `walk`.
- Dependencies/integration: depends entirely on generic `xbitmap64_*`; this header exists to make call sites type-specific and less error-prone in scrub/repair code.
- Risks/study notes: no local validation or locking; semantics are whatever `xbitmap64` provides. It is purely an adapter layer.
