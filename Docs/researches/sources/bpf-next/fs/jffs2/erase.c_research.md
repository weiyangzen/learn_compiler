# Research: sources/bpf-next/fs/jffs2/erase.c

Source group: `group-003597-4674ec960ab9`
Grouped report: `Docs/researches/groups/group-003597-4674ec960ab9_research.md`

## `sources/bpf-next/fs/jffs2/erase.c`
- Purpose: erase-block lifecycle management: submit erases, verify erased blocks, write clean markers, recycle or quarantine bad blocks, and free node refs for erased blocks.
- Important symbols/config: `jffs2_erase_pending_blocks()`, `jffs2_erase_block()`, `jffs2_erase_succeeded()`, `jffs2_erase_failed()`, `jffs2_mark_erased_block()`, `jffs2_block_check_erase()`, and `jffs2_free_jeb_node_refs()`.
- Dependencies: MTD erase/read/point APIs, block/accounting lists in `jffs2_sb_info`, cleanmarker helpers, and raw-node-ref structures from `nodelist.h`.
- Integration role: consumes fully dirty GC output and returns verified free blocks to allocation, or moves failing media to bad-block handling.
- Risks: heavy lock choreography across `erase_free_sem` and `erase_completion_lock`; error paths refile blocks between multiple lists and must keep accounting exact; `jffs2_remove_node_refs_from_ino_list()` walks mixed raw-ref/inode-cache terminal structures and is subtle.
- Study notes: cleanmarker handling diverges for OOB-vs-inline storage; erase verification prefers `mtd_point()` full-block reads and falls back to paged reads.
