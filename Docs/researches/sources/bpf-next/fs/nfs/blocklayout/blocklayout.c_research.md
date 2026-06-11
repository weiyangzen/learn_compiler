# Research: sources/bpf-next/fs/nfs/blocklayout/blocklayout.c

Source group: `group-003607-cb97dff5f543`
Grouped report: `Docs/researches/groups/group-003607-cb97dff5f543_research.md`

## `sources/bpf-next/fs/nfs/blocklayout/blocklayout.c`
Purpose: pNFS block/scsi layout driver implementation handling layout decode/validation, bio-based direct block reads and writes, deviceid lookup/registration, extent-tree integration, and layoutdriver registration. Important symbols: bio completion aggregation via `struct parallel_io`, `bl_read_pagelist()/bl_write_pagelist()`, layout decode helpers (`bl_alloc_extent`, `bl_alloc_lseg`, `verify_extent`), pageio ops (`bl_pg_*`), layoutcommit hooks, and module init registering two layoutdriver types (`LAYOUT_BLOCK_VOLUME`, `LAYOUT_SCSI`). Dependencies/integration: depends heavily on NFS pNFS core (`pnfs_*`, `nfs4_*`), extent tree/device helpers from sibling files, bio/block layer APIs, and NFS pageio callbacks. Risks: on-disk/layout correctness is guarded by strict extent validation and alignment rules; error handling marks devices/layouts unavailable, and concurrent completion is refcounted through `parallel_io`, so bugs here can corrupt I/O routing or leak completion state.
