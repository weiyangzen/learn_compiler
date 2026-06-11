# Research: sources/bpf-next/fs/netfs/write_issue.c

Source group: `group-003607-cb97dff5f543`
Grouped report: `Docs/researches/groups/group-003607-cb97dff5f543_research.md`

## `sources/bpf-next/fs/netfs/write_issue.c`
Purpose: high-level writeback and writethrough request construction/issuance, including multi-stream subdivision of folio data to server and cache. Important symbols: `netfs_create_write_req()`, `netfs_prepare_write()`, `netfs_issue_write()`, `netfs_advance_write()`, `netfs_writepages()`, `netfs_begin_writethrough()`, `netfs_end_writethrough()`, and `netfs_writeback_single()`. Dependencies/integration: uses rolling buffers, write collectors, FS hooks (`prepare_write`, `issue_write`, `begin_writeback`), and FS-Cache write operations when enabled. Risks: this is the densest integration point; subtle cases include group discontinuities, streaming-write partial folios, copy-to-cache-only folios, async collector wakeups, and maintaining `issued_to`/iterator alignment.
