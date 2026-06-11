# Research: sources/bpf-next/fs/nfs/blocklayout/dev.c

Source group: `group-003608-bc8f955b3c68`
Grouped report: `Docs/researches/groups/group-003608-bc8f955b3c68_research.md`

## `sources/bpf-next/fs/nfs/blocklayout/dev.c`
- Purpose: parses pNFS block-layout deviceid XDR, constructs `pnfs_block_dev` trees for simple/slice/concat/stripe/SCSI volumes, opens backing block devices, and manages SCSI persistent reservation registration.
- Important symbols: `nfs4_block_decode_volume()` decodes on-wire volume descriptors; `bl_parse_*()` materializes runtime devices; `bl_register_dev()` / `bl_unregister_dev()` recurse over composite trees; `bl_map_simple()`, `bl_map_concat()`, and `bl_map_stripe()` translate file offsets to block-device mappings.
- Dependencies: XDR helpers from `nfs_xdr.h`, block-device helpers (`bdev_file_open_by_dev`, `bdev_nr_bytes`, `file_bdev`), SCSI PR ops via `bd_disk->fops->pr_ops`, and blocklayout-local types/macros from `blocklayout.h`.
- Integration role: this is the bridge from server-provided layout metadata to actual Linux block devices used by the block-layout driver; `bl_alloc_deviceid_node()` is the top-level allocator that attaches the decoded tree to the NFS deviceid cache.
- Risks: `bl_alloc_deviceid_node()` trusts `nr_volumes` enough to allocate an array without an explicit upper bound check in this file; SCSI path resolution is distro-heuristic (`dm-uuid-mpath-0x`, `wwn-0x`, `nvme-eui.`); `bl_map_stripe()` assumes child mapping succeeds and does not check the child `map()` return value.
- Study notes: the last decoded volume (`nr_volumes - 1`) is treated as the root of the composed layout; composite nodes use `children[]` plus function-pointer dispatch in `dev->map`, while leaves hold `bdev_file` and optional PR key state.
