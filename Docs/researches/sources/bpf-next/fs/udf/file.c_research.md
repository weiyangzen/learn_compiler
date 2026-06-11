# Research: sources/bpf-next/fs/udf/file.c

Source group: `group-003679-6c6927028da1`
Grouped report: `Docs/researches/groups/group-003679-6c6927028da1_research.md`

## `sources/bpf-next/fs/udf/file.c`
- Implements regular-file VFS operations, mmap write-fault handling, ioctl support, fsync, and setattr for UDF.
- Important functions are `udf_page_mkwrite()`, `udf_file_write_iter()`, `udf_ioctl()`, `udf_release_file()`, `udf_file_mmap()`, `udf_fsync()`, and `udf_setattr()`. Exported ops are `udf_file_operations` and `udf_file_inode_operations`.
- Dependencies are generic file/block helpers, UDF block mapping and inline-file conversion (`udf_expand_file_adinicb`), truncate/grow support (`udf_setsize`), metadata-buffer sync, and capability checks for privileged ioctls.
- Integration role: this is the VFS bridge for regular files after `inode.c` classifies a file entry as regular.
- Risks: inline AD-in-ICB files require special handling across mmap, write, and truncate paths; missing a special case would corrupt inline data. `UDF_RELOCATE_BLOCKS` is privileged but directly exposes relocation behavior to userspace.
- Study notes: mapped writes allocate blocks in `page_mkwrite`, not during writeback; inline files update `i_lenAlloc` after successful writes; `release` discards preallocation and trims tail extents when the last writer closes.
