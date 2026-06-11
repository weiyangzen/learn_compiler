# Research: sources/bpf-next/fs/xfs/libxfs/xfs_dir2_data.c

Source group: `group-003688-14b1133e6b90`
Grouped report: `Docs/researches/groups/group-003688-14b1133e6b90_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_dir2_data.c`
- Purpose: implements XFS dir2/dir3 data-block mechanics for directory entry storage, free-space tracking, block initialization, logging, and buffer verification for both pure data blocks and block-format directories.
- Important symbols/configuration: `xfs_dir2_data_bestfree_p` abstracts v2 vs v3 header layout; `xfs_dir2_data_entry_tag_p`, `xfs_dir2_data_get_ftype`, `xfs_dir2_data_put_ftype` handle per-entry trailer metadata; `__xfs_dir3_data_check` is the main structural verifier; `xfs_dir3_data_buf_ops` / readahead ops wire buffer magic, CRC, and verifier callbacks; `xfs_dir2_data_make_free`, `xfs_dir2_data_use_free`, `xfs_dir2_data_freescan`, `xfs_dir2_data_freeinsert` maintain the 3-slot `bestfree` summary.
- Dependencies: heavily tied to `xfs_mount` feature bits (`xfs_has_crc`, `xfs_has_ftype`), directory geometry (`m_dir_geo`), transaction logging (`xfs_trans_log_buf`), DA buffer IO, and leaf/block helpers such as `xfs_dir2_block_tail_p`, `xfs_dir2_hashname`, `xfs_dir3_data_end_offset`.
- Integration role: this is the low-level allocator/editor used by block, leaf, and node directory formats when adding/removing entries; `xfs_exchmaps.c` also reuses directory conversion helpers indirectly.
- Risks: correctness depends on synchronized updates between unused regions, tail tags, and `bestfree`; `needscan`/`needlog` fast paths are subtle and corruption-sensitive; verifier logic assumes no overlapping free regions and strict leaf/hash consistency for block-format directories.
- Study notes: trace the lifecycle `xfs_dir3_data_init` -> `xfs_dir2_data_use_free`/`make_free` -> `xfs_dir2_data_log_*`; pay attention to how block-format directories share the same data verifier but terminate entry scanning at `xfs_dir3_data_end_offset`.
