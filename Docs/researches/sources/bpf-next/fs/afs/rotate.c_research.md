# Research: sources/bpf-next/fs/afs/rotate.c

Source group: `group-003525-bbc9052775a2`
Grouped report: `Docs/researches/groups/group-003525-bbc9052775a2_research.md`

## `sources/bpf-next/fs/afs/rotate.c`
- Purpose: core fileserver/address rotation engine for `afs_operation`.
- Important symbols/configuration: `afs_select_fileserver()`, `afs_start_fs_iteration()`, `afs_sleep_and_retry()`, `afs_busy()`, `afs_dump_edestaddrreq()`; uses `AFS_OPERATION_*` flags and server-entry exclusion/busy/offline markers.
- Dependencies: volume status refresh, server record validation, endpoint probing, address preferences, UAE/VICE abort semantics, callback server pinning on `vnode->cb_server`.
- Integration role: decides which server/address to use, when to retry same server, when to rotate, and when to refresh VL/volume state after `VNOVOL`, `VMOVED`, `VBUSY`, capability downgrade, or transport failures.
- Risks: behavior depends on subtle interaction between raw abort code, normalized errno, replication state, file-lock constraints (`CUR_ONLY`), and in-flight probe freshness; incorrect flag handling can cause infinite retries or stale callback affinity.
- Study notes: this is the execution policy heart of the client; follow one loop through `start -> pick_server -> iterate_address -> evaluate call result`.
