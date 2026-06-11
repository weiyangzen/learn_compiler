# Research: sources/bpf-next/fs/jffs2/wbuf.c

Source group: `group-003598-08c7815d2328`
Grouped report: `Docs/researches/groups/group-003598-08c7815d2328_research.md`

## `sources/bpf-next/fs/jffs2/wbuf.c`
- Purpose: media-specific write-buffer implementation for NAND/DataFlash/NOR-without-bit-write, including buffered writes, delayed flush, recovery after write failure, OOB cleanmarker handling, and bad-block marking.
- Important symbols: `jffs2_flash_writev()`, `jffs2_flash_write()`, `jffs2_flash_read()`, `__jffs2_flush_wbuf()`, `jffs2_flush_wbuf_gc()`, `jffs2_flush_wbuf_pad()`, `jffs2_wbuf_recover()`, `jffs2_check_oob_empty()`, `jffs2_check_nand_cleanmarker()`, `jffs2_write_nand_badblock()`, `jffs2_*_flash_setup/cleanup()`.
- Key configuration: active only under `CONFIG_JFFS2_FS_WRITEBUFFER`; optional `CONFIG_JFFS2_FS_WBUF_VERIFY` adds post-write verification; media-type setup differs for NAND, DataFlash, NOR write-buffered flash, and UBI volumes.
- Dependencies: MTD read/write/OOB APIs, `wbuf_sem`, delayed workqueues, allocator/accounting code, GC helpers, summary collection, and in-core inode/node-ref repair logic.
- Integration role: this file is the abstraction boundary that makes higher-level JFFS2 code operate uniformly across media with very different write semantics.
- Risks: most complex recovery code in the subset. `jffs2_wbuf_recover()` rewrites live nodes, retargets in-core references, and reclassifies bad blocks; any bug risks silent data loss or inode ref corruption. Locking spans `alloc_sem`, `wbuf_sem`, and `erase_completion_lock`.
- Study notes: understand three layers separately: normal buffered write path, flush policies (`PAD_*` modes), and recovery/refile path after write failure.
