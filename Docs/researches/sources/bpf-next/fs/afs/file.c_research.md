# Research: sources/bpf-next/fs/afs/file.c

Source group: `group-003524-13ebfbec8547`
Grouped report: `Docs/researches/groups/group-003524-13ebfbec8547_research.md`

## `sources/bpf-next/fs/afs/file.c`
- **Purpose:** Regular-file I/O layer integrating AFS with the Linux `netfs` helpers, page cache, mmap, splice, and writeback-key tracking.
- **Key symbols:** `afs_file_operations`, `afs_file_aops`, `afs_req_ops`, `afs_open()`, `afs_release()`, `afs_issue_read()`, `afs_fetch_data_operation`, `afs_add_open_mmap()` / `afs_drop_open_mmap()`.
- **Dependencies/integration:** Uses auth keys from open files, async RPC/data fetch from `fsclient.c`, operation lifecycle from `fs_operation.c`, callback validity from inode/vnode state, and fscache for cookie use/unuse.
- **Risks/study notes:** There are three related lifetimes to track: file auth key, cached writeback key, and per-request `netfs_priv`. Async fetch paths split completion across workqueue callbacks and server rotation. Mmap accounting feeds callback-break behavior through `cb_nr_mmap` and `open_mmaps`.
