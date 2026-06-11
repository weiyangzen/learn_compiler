# Research: sources/bpf-next/fs/udf/dir.c

Source group: `group-003679-6c6927028da1`
Grouped report: `Docs/researches/groups/group-003679-6c6927028da1_research.md`

## `sources/bpf-next/fs/udf/dir.c`
- Provides VFS directory file operations and readdir behavior on top of the lower-level file-identifier iterator.
- Key functions are `udf_readdir()`, `udf_dir_open()`, `udf_dir_release()`, and `udf_dir_llseek()`. Exported integration surface is `udf_dir_operations`.
- Dependencies are the iterator API from `directory.c`, inode i_version tracking, UDF mount flags (`UDF_FLAG_UNDELETE`, `UDF_FLAG_UNHIDE`), filename decoding, and generic VFS directory helpers.
- Integration role: used by `inode.c` when a UDF file entry is recognized as a directory.
- Risks: if the directory changes or userspace seeks arbitrarily, `udf_readdir()` may rescan from the start to validate position because UDF has no robust self-identifying dirent boundary marker; type emission is always `DT_UNKNOWN`.
- Study notes: `ctx->pos` is not a raw byte offset. The code stores `((iter.pos >> 2) + 1)`, preserving 4-byte alignment semantics while reserving `0` for `"."`.
