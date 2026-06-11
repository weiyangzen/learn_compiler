# Research: sources/bpf-next/fs/ocfs2/aops.c

Source group: `group-003639-fbb249368102`
Grouped report: `Docs/researches/groups/group-003639-fbb249368102_research.md`

## `sources/bpf-next/fs/ocfs2/aops.c`
Core OCFS2 `address_space_operations` implementation: buffered read/write, readahead, `bmap`, direct I/O, inline-data handling, extent lookup, allocation/zeroing, and writeback. Important symbols are `ocfs2_get_block()`, `ocfs2_read_folio()`, `ocfs2_write_begin_nolock()/ocfs2_write_end_nolock()`, the write-state structs `ocfs2_write_ctxt` / `ocfs2_write_cluster_desc`, DIO helpers `ocfs2_dio_wr_get_block()` / `ocfs2_dio_end_io_write()`, and exported `ocfs2_aops`. It integrates extent-map lookups, inode/DLM locking, `ip_alloc_sem`, journaling/quota/refcount COW/orphan handling, and special sparse vs non-sparse plus inline-data cases; main risks are subtle lock ordering, page-vs-cluster boundary math, unwritten-extent state transitions, and reliance on `iocb->private` bit encoding for DIO lock state. Study the control flow by splitting it into read path, buffered write path, and direct-I/O path, then track when metadata changes happen before versus after data I/O.
