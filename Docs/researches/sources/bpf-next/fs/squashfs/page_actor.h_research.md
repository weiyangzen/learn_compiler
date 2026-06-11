# Research: sources/bpf-next/fs/squashfs/page_actor.h

Source group: `group-003673-5cad9c738ca1`
Grouped report: `Docs/researches/groups/group-003673-5cad9c738ca1_research.md`

## `sources/bpf-next/fs/squashfs/page_actor.h`
- Purpose: declares `struct squashfs_page_actor` and inline helpers.
- Important symbols: union of `buffer` vs `page`, function pointers for first/next/finish, `tmp_buffer`, `alloc_buffer`, `next_index`, `returned_pages`, `last_page`; inline `squashfs_page_actor_free()`.
- Dependencies: page actor users across block/decompressor/file code.
- Integration role: lightweight ABI between higher-level readers and codec backends.
- Risks: `squashfs_page_actor_free()` signals incomplete traversal by returning `ERR_PTR(-EIO)` instead of a page, so callers must test with `IS_ERR()`.
- Study notes: `squashfs_actor_nobuff()` can disable temp-buffer use after actor creation.
