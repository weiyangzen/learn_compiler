# Research: sources/bpf-next/fs/xfs/xfs_buf_mem.c

Source group: `group-003700-687386533504`
Grouped report: `Docs/researches/groups/group-003700-687386533504_research.md`

## `sources/bpf-next/fs/xfs/xfs_buf_mem.c`
- Purpose: provides an XFS buffer target backed by an internal shmem file instead of a block device, for ephemeral in-memory metadata structures.
- Important symbols: `xmbuf_alloc`, `xmbuf_free`, `xmbuf_map_backing_mem`, `xmbuf_finalize`, `xmbuf_trans_bdetach`, `xmbuf_verify_daddr`.
- Dependencies/configuration: depends on shmem (`shmem_kernel_file_setup`, `shmem_get_folio`, `shmem_truncate_range`), XFS buftarg initialization, and standard buffer log item detachment. Assumes `PAGE_SIZE` block size and direct folio mapping.
- Integration role: lets higher XFS code reuse the buffer cache / transaction / verifier machinery for memory-only btrees or repair staging.
- Risks: only single-map, page-sized buffers are supported; highmem is explicitly disallowed. `xmbuf_trans_bdetach` force-clears BLI flags and loops through `xfs_trans_bdetach`, so misuse outside the expected transaction state could be surprising.
