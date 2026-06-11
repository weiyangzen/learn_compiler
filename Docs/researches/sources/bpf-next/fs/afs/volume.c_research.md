# Research: sources/bpf-next/fs/afs/volume.c

Source group: `group-003526-9213667b913e`
Grouped report: `Docs/researches/groups/group-003526-9213667b913e_research.md`

## `sources/bpf-next/fs/afs/volume.c`
Purpose: lifecycle and cache management for `struct afs_volume`, including lookup via VLDB, insertion into a cell RB-tree, activation/deactivation, and periodic status refresh. Core symbols are `afs_insert_volume_into_cell()`, `afs_alloc_volume()`, `afs_create_volume()`, `afs_update_volume_status()`, and the reference-counted destructor path using `schedule_work()`. Integration spans VL lookup, server-list attachment, cell ownership, and vnode operations that call `afs_check_volume_status()`; risks are RCU/seqlock replacement of duplicate volumes, update wait-bit coordination, and type-selection logic that must honor RW/RO/backup semantics.
