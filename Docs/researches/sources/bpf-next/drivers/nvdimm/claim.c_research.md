# Research: sources/bpf-next/drivers/nvdimm/claim.c

Source group: `group-002930-66481af8ca0f`
Grouped report: `Docs/researches/groups/group-002930-66481af8ca0f_research.md`

## `sources/bpf-next/drivers/nvdimm/claim.c`
- Provides namespace claim/attach/detach mechanics shared by BTT, PFN, and DAX personalities, plus generic namespace-I/O read/write support and generic superblock checksumming.
- Important symbols are `__nd_attach_ndns`, `__nd_detach_ndns`, `nd_namespace_store`, `nd_sb_checksum`, `nsio_rw_bytes`, and `devm_nsio_enable/disable`. Dependencies include bus locking, badblock queries/clearing, `memcpy_flushcache`, `copy_mc_to_kernel`, and namespace I/O resource mapping.
- Integration role is the bridge between generic namespaces and claiming personalities. Risks/study points are the strict requirement that reconfiguration holds the bus mutex, the poison-clear path only working for aligned non-atomic writes, and the fact that `nd_sb_checksum` assumes all supported superblocks are exactly 4 KiB.
