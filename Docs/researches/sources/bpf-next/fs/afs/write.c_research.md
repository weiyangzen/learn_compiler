# Research: sources/bpf-next/fs/afs/write.c

Source group: `group-003526-9213667b913e`
Grouped report: `Docs/researches/groups/group-003526-9213667b913e_research.md`

## `sources/bpf-next/fs/afs/write.c`
Purpose: AFS writeback bridge between netfs writeback and AFS/YFS store-data RPCs. Important symbols are `afs_get_writeback_key()`, `afs_issue_write_worker()`, `afs_prepare_write()`, `afs_retry_request()`, and `afs_prune_wb_keys()`, with `afs_store_data_operation` selecting protocol-specific RPC issuers. Integration is with `netfs_io_request/subrequest`, vnode validation, cached auth keys, and `afs_operation`; risks center on rotating expired keys correctly, async worker retry behavior, and locking around `wb_keys`/`validate_lock`.
