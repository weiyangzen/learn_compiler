# Research: sources/bpf-next/fs/udf/udf_sb.h

Source group: `group-003680-d3a5df2c4ef6`
Grouped report: `Docs/researches/groups/group-003680-d3a5df2c4ef6_research.md`

## `sources/bpf-next/fs/udf/udf_sb.h`
- **Purpose:** UDF superblock-private runtime structures, feature flags, partition-map types, and helper accessors.
- **Key symbols:** Flag bits like `UDF_FLAG_USE_AD_IN_ICB`, `UDF_FLAG_STRICT`, `UDF_FLAG_RW_INCOMPAT`; partition type constants such as `UDF_VIRTUAL_MAP20` and `UDF_METADATA_MAP25`; per-map payload structs (`udf_meta_data`, `udf_sparing_data`, `udf_virtual_data`, `udf_bitmap`); `struct udf_sb_info` holds mount options, partition maps, LVID buffer, session/anchor/last-block state, NLS map, VAT inode, and allocation mutex.
- **Dependencies / integration:** This is the central shared state API for `super.c`, `partition.c`, directory operations, and allocation logic.
- **Risks / study notes:** Flag meaning matters for mount-mode transitions and feature gating. `s_lvid_dirty` is protected by `s_alloc_mutex`; credentials are separately protected by `s_cred_lock`.
