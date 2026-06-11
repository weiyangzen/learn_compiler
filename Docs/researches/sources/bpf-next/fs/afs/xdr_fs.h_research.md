# Research: sources/bpf-next/fs/afs/xdr_fs.h

Source group: `group-003526-9213667b913e`
Grouped report: `Docs/researches/groups/group-003526-9213667b913e_research.md`

## `sources/bpf-next/fs/afs/xdr_fs.h`
Purpose: on-wire layout definitions for AFS file-server status and directory pages. Important contents are `struct afs_xdr_AFSFetchStatus`, packed directory block/dirent/header layouts, size constants, and `afs_dir_calc_slots()` which intentionally preserves the historic “16-byte first-slot” miscalculation. Integration is ABI-critical for directory parsing/serialization and status decode code elsewhere; study notes: `__packed` and the standardized slot-count quirk mean even “cleanup” changes here are protocol-sensitive.
