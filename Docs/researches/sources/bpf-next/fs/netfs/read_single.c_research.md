# Research: sources/bpf-next/fs/netfs/read_single.c

Source group: `group-003607-cb97dff5f543`
Grouped report: `Docs/researches/groups/group-003607-cb97dff5f543_research.md`

## `sources/bpf-next/fs/netfs/read_single.c`
Purpose: synchronous read path for monolithic objects that must be fetched as one logical blob, such as AFS directory content. Important symbols: `netfs_single_mark_inode_dirty()`, `netfs_read_single()`, and single-read helpers for cache prepare/read/dispatch. Dependencies/integration: uses ordinary request/subrequest machinery but restricts itself to one subrequest stream and optionally uses FS-Cache for read-through/copyback behavior. Risks: assumes object fits the single-request model and depends on upper layers to provide a preinitialized netfs inode context.
