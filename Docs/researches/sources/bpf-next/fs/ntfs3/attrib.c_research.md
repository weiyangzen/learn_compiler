# Research: sources/bpf-next/fs/ntfs3/attrib.c

Source group: `group-003634-2753a7da9c9d`
Grouped report: `Docs/researches/groups/group-003634-2753a7da9c9d_research.md`

## `sources/bpf-next/fs/ntfs3/attrib.c`
- Purpose: core attribute storage engine for `ntfs3`; manages resident/nonresident attributes, runlists, allocation/deallocation, delayed allocation, compression/sparseness, and range mutation.
- Important symbols/config:
  - Preallocation heuristics: `NTFS_MIN_LOG2_OF_CLUMP`, `NTFS_MAX_LOG2_OF_CLUMP`, `get_pre_allocated()`.
  - Run loading/allocation: `attr_load_runs()`, `attr_allocate_clusters()`, `run_deallocate_ex()`.
  - Size/form transitions: `attr_make_nonresident()`, `attr_set_size_res()`, `attr_set_size_ex()`, `attr_force_nonresident()`.
  - Block mapping/data path: `attr_data_get_block()`, `attr_data_get_block_locked()`, `attr_data_write_resident()`.
  - Compression/sparse helpers: `attr_is_frame_compressed()`, `attr_allocate_frame()`, `attr_wof_frame_info()`.
  - Range mutation: `attr_collapse_range()`, `attr_punch_hole()`, `attr_insert_range()`.
- Dependencies/integration:
  - Sits at the center of file/data management, depending on runlist helpers, MFT record packing, attribute-list support, delayed-allocation accounting, and block I/O (`blkdev_issue_zeroout`).
  - Integrates directly with inode size/bytes accounting and parent-directory duplicate info updates.
- Risks:
  - Very high complexity: many paths mutate on-disk metadata and in-memory runlists together, with partial rollback and fallback to `_ntfs_bad_inode()` on irrecoverable inconsistency.
  - Delayed allocation (`run_da`), attribute-list growth, and compressed-frame alignment all create re-entry/retry paths where layout can change mid-operation.
  - Special LCN sentinels (`SPARSE_LCN`, `DELALLOC_LCN`, `RESIDENT_LCN`, `EOF_LCN`, `COMPRESSED_LCN`) are semantically dense and easy to misuse.
- Study notes:
  - Start with `attr_set_size_ex()` and `attr_data_get_block_locked()`; they expose most invariants.
  - Track the distinction between `data_size`, `valid_size`, `alloc_size`, and `total_size`.
  - For compressed/sparse files, frame alignment via `attr->nres.c_unit` is critical.
