# Research: sources/bpf-next/fs/nilfs2/segment.c

Source group: `group-003624-7d8232d13751`
Grouped report: `Docs/researches/groups/group-003624-7d8232d13751_research.md`

## `sources/bpf-next/fs/nilfs2/segment.c`
- Purpose: implements the NILFS segment constructor, transaction locking, background log-writer thread, dirty-block collection, checkpoint/super-root creation, and fsync-like dsync segment construction.
- Important symbols: construction modes `SC_LSEG_SR`, `SC_LSEG_DSYNC`, `SC_FLUSH_FILE`, `SC_FLUSH_DAT`; collection stages `NILFS_ST_*`; `struct nilfs_sc_operations` abstracts per-file-type binfo formatting; `nilfs_transaction_begin/commit/abort`; `nilfs_construct_segment`; `nilfs_attach_log_writer` / `nilfs_detach_log_writer`.
- Core flow: gather dirty regular files and metadata files, pack them into one or more `nilfs_segment_buffer`s, assign physical block numbers through bmaps, finalize checkpoint/super-root metadata, checksum and submit writes, then update in-memory segment cursors and inode state.
- Dependencies: nearly every NILFS subsystem, especially `page.h`, `segment.h`, `segbuf.h`, `sufile.h`, `cpfile.h`, `ifile.h`, `btnode.h`, and tracepoints.
- Integration role: this is the writeback heart of NILFS. Namespace operations, metadata updates, GC, resize, recovery, and sync paths all serialize through this machinery.
- Risks: locking is intricate (`ns_segctor_sem`, `current->journal_info`, inode dirty lists, waitqueues, timer, kthread); multi-segment retries on `-E2BIG` require rollback of sufile frees; completion paths must balance folio writeback and dirty-buffer state even for split btree-node pages.
- Study notes: `nilfs_transaction_begin()` uses a read lock for ordinary filesystem operations while the constructor takes the write lock; dsync mode writes data-only logs without a super root unless strict-order or incompatible state forces a full segment.
