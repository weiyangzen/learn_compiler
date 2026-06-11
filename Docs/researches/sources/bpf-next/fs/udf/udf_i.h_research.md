# Research: sources/bpf-next/fs/udf/udf_i.h

Source group: `group-003680-d3a5df2c4ef6`
Grouped report: `Docs/researches/groups/group-003680-d3a5df2c4ef6_research.md`

## `sources/bpf-next/fs/udf/udf_i.h`
- **Purpose:** Core in-memory UDF inode structures and extent-cache metadata.
- **Key symbols:** `struct extent_position` identifies a current extent descriptor location; `struct udf_ext_cache` caches a logical start plus extent position; `struct udf_inode_info` carries on-disk location, EA/allocation lengths, extent length, allocation format flags, inline data pointer, stream info, metadata buffer list, extent cache, and the embedded VFS inode.
- **Dependencies / integration:** Used across every UDF source file. `UDF_I()` is the standard cast from `struct inode *` to UDF-private state.
- **Risks / study notes:** Comments define the locking contract: `i_data_sem` and inode mutex serialize extent and allocation changes, with directories using inode mutex alone. Understanding these fields is necessary before reading `namei.c`, `truncate.c`, or inode/block-mapping code outside this subset.
