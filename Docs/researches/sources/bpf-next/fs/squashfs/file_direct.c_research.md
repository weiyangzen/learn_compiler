# Research: sources/bpf-next/fs/squashfs/file_direct.c

Source group: `group-003673-5cad9c738ca1`
Grouped report: `Docs/researches/groups/group-003673-5cad9c738ca1_research.md`

## `sources/bpf-next/fs/squashfs/file_direct.c`
- Purpose: datablock read strategy that decompresses directly into page-cache pages.
- Important symbols: `squashfs_readpage_block()` collects relevant pages for the filesystem block, builds a special page actor, calls `squashfs_read_data()`, then marks pages uptodate.
- Dependencies: page cache grabbing, `squashfs_page_actor_init_special()`, direct decompression support from page actors/backends.
- Integration role: selected by `CONFIG_SQUASHFS_FILE_DIRECT`; avoids the extra memcpy from `file_cache.c`.
- Risks: more complex partial-page handling and error cleanup; gaps in grabbed pages rely on actor temp-buffer semantics for backends with `alloc_buffer`.
- Study notes: it may skip pages already uptodate within the same SquashFS block.
