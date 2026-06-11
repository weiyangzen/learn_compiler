# Research: sources/bpf-next/fs/udf/partition.c

Source group: `group-003680-d3a5df2c4ef6`
Grouped report: `Docs/researches/groups/group-003680-d3a5df2c4ef6_research.md`

## `sources/bpf-next/fs/udf/partition.c`
- **Purpose:** Logical-to-physical block translation for plain, virtual, sparable, and metadata UDF partitions, plus sparing-table relocation updates.
- **Key symbols:** `udf_get_pblock()` dispatches through `udf_part_map::s_partition_func`; `udf_get_pblock_virt15()/virt20()` dereference VAT entries; `udf_get_pblock_spar15()` consults `sparingTable`; `udf_relocate_blocks()` edits sparing maps under `s_alloc_mutex`; `udf_get_pblock_meta25()` reads metadata or mirror metadata extents via `udf_try_read_meta()`.
- **Dependencies / integration:** Consumes partition-map state populated in `super.c`, VAT inode state, metadata inodes, and extent walkers like `inode_bmap()`. Every descriptor or file-data read that starts from logical UDF block addresses eventually depends on these translators.
- **Risks / study notes:** Translation returns `0xFFFFFFFF` as the generic invalid physical block sentinel. Virtual-map recursion is explicitly detected. Metadata reads fall back from metadata to mirror only if the main metadata file is present but lookup fails.
