# Research: sources/bpf-next/fs/squashfs/page_actor.c

Source group: `group-003673-5cad9c738ca1`
Grouped report: `Docs/researches/groups/group-003673-5cad9c738ca1_research.md`

## `sources/bpf-next/fs/squashfs/page_actor.c`
- Purpose: implements the abstraction used by decompressors to emit output either into cached heap buffers or directly into page-cache pages.
- Important symbols: buffer actor (`squashfs_page_actor_init()`), direct actor (`squashfs_page_actor_init_special()`), internal page-advance helpers (`handle_next_page`, `direct_*`, `cache_*`).
- Dependencies: page mapping APIs, `msblk->decompressor->alloc_buffer`.
- Integration role: decouples decompressor backends from the exact output destination model chosen by higher-level read code.
- Risks: callers must not sleep between `squashfs_first_page()` and `squashfs_finish_page()`; direct actor behavior for missing pages depends on `alloc_buffer` and may return `ERR_PTR(-ENOMEM)` or a temp buffer.
- Study notes: `last_page` tracking is used by callers to zero-fill trailing bytes only when the actor consumed the expected page sequence.
