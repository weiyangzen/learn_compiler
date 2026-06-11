# Research: sources/bpf-next/fs/coda/cache.c

Source group: `group-003556-0ad05c521fd9`
Grouped report: `Docs/researches/groups/group-003556-0ad05c521fd9_research.md`

## `sources/bpf-next/fs/coda/cache.c`
Purpose: permission-cache epoching plus dentry/inode invalidation helpers for Coda.
Key symbols: global `permission_epoch`, per-inode permission cache ops (`coda_cache_enter/check/clear_inode/clear_all`), and subtree invalidation helpers (`coda_flag_children`, `coda_flag_inode_children`).
Dependencies/integration: depends on `coda_inode_info` cached fields and flagging via `coda_flag_inode`; used by permission/revalidation paths in directory code.
Risks/study notes: cache validity is keyed by current fsuid and global epoch only, so it is intentionally coarse. Child-flag propagation walks `d_children` under parent `d_lock` with RCU; invalidation is flag-based and completed later by dentry/inode revalidation paths.
