# Research: sources/bpf-next/fs/afs/vl_rotate.c

Source group: `group-003526-9213667b913e`
Grouped report: `Docs/researches/groups/group-003526-9213667b913e_research.md`

## `sources/bpf-next/fs/afs/vl_rotate.c`
Purpose: state machine for choosing/rotating AFS VL servers and their addresses across retries. Key entry points are `afs_begin_vlserver_operation()`, `afs_select_vlserver()`, and `afs_end_vlserver_operation()`, operating on `struct afs_vl_cursor` plus cell DNS/server-list state from `internal.h` and `afs_vl.h`. Integration is with probe infrastructure (`afs_send_vl_probes()`, `afs_wait_for_vl_probes()`), address/server refcounting, and higher-level VL RPC loops; main risks are subtle retry semantics, concurrent preferred-address updates, and many error-code-specific branches that control whether iteration stops, retries, or restarts.
