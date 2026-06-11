# Research: sources/bpf-next/fs/ntfs/runlist.c

Source group: `group-003633-96b92c855deb`
Grouped report: `Docs/researches/groups/group-003633-96b92c855deb_research.md`

## `sources/bpf-next/fs/ntfs/runlist.c`
Purpose: in-memory runlist manipulation plus mapping-pairs decompression/building for non-resident NTFS attributes.

Important symbols:
- Memory helpers: `ntfs_rl_realloc()`, `ntfs_rl_realloc_nofail()`, `ntfs_rl_mm()`, `ntfs_rl_mc()`.
- Merge machinery: `ntfs_runlists_merge()` with helpers `ntfs_rl_append/insert/replace/split()` and mergeability checks.
- Mapping-pairs conversion: `ntfs_mapping_pairs_decompress()`, `ntfs_get_size_for_mapping_pairs()`, `ntfs_mapping_pairs_build()`.
- Query/update helpers: `ntfs_rl_vcn_to_lcn()`, `ntfs_rl_find_vcn_nolock()`, `ntfs_rl_truncate_nolock()`, `ntfs_rl_sparse()`, `ntfs_rl_get_compressed_size()`.
- Range-edit helpers: `ntfs_rl_insert_range()`, `ntfs_rl_punch_hole()`, `ntfs_rl_collapse_range()`.

Dependencies:
- Uses `ntfs.h`, `attrib.h`, `overflow.h`, and runlist constants from `runlist.h`.

Integration role:
- This is the translation layer between on-disk mapping pairs and the in-memory VCN→LCN map used by attribute I/O, MFT growth, sparse/compressed handling, and cluster allocation.

Risks:
- Merge/split logic is subtle and shape-dependent; incorrect VCN/LCN continuity handling will silently corrupt mappings.
- Multiple paths distinguish `LCN_HOLE`, `LCN_DELALLOC`, `LCN_RL_NOT_MAPPED`, and `LCN_ENOENT`; these sentinels drive both I/O and serialization behavior.
- Mapping-pair parsing defends against overflow and malformed metadata, but this is still a high-risk parser for attacker-controlled disk state.
- Several functions free and replace runlist buffers on success; callers must not retain stale element pointers across operations.

Study notes:
- Start with sentinel semantics from `runlist.h`, then read `ntfs_mapping_pairs_decompress()` and `ntfs_mapping_pairs_build()` as inverses.
- `ntfs_runlists_merge()` is the key composition routine used when new extents are mapped or allocated.
