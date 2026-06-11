# Research: sources/bpf-next/fs/udf/truncate.c

Source group: `group-003680-d3a5df2c4ef6`
Grouped report: `Docs/researches/groups/group-003680-d3a5df2c4ef6_research.md`

## `sources/bpf-next/fs/udf/truncate.c`
- **Purpose:** Extent truncation and preallocation discard for UDF files, including indirect allocation extent cleanup.
- **Key symbols:** `extent_trunc()` rewrites a single extent and frees dropped blocks as needed; `udf_truncate_tail_extent()` trims only the final extent to match `i_size`; `udf_discard_prealloc()` removes trailing preallocated `EXT_NOT_RECORDED_ALLOCATED` extents; `udf_truncate_extents()` is the full shrink path that walks extent descriptors and frees post-EOF storage.
- **Dependencies / integration:** Relies on extent iterators and writers from inode/balloc code (`udf_next_aext`, `udf_write_aext`, `udf_delete_aext`, `udf_free_blocks`) plus allocation-descriptor layout decisions from `udf_inode_info`.
- **Risks / study notes:** The code assumes shrinking only; growth must go elsewhere. There are explicit warnings for corrupted cases like extents extending well past EOF. Allocation extent descriptors are retagged with `udf_update_tag()` when indirect extent blocks shrink.
