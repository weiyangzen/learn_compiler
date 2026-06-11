# Research: sources/bpf-next/fs/ecryptfs/read_write.c

Source group: `group-003563-2625d678d197`
Grouped report: `Docs/researches/groups/group-003563-2625d678d197_research.md`

## `sources/bpf-next/fs/ecryptfs/read_write.c`
- Purpose: lower-file read/write helpers and a page-by-page generic write path for eCryptfs files.
- Important symbols: `ecryptfs_write_lower()`, `ecryptfs_write_lower_page_segment()`, `ecryptfs_write()`, `ecryptfs_read_lower()`, and `ecryptfs_read_lower_page_segment()`.
- Dependencies/integration: these are the low-level VFS bridge used by `mmap.c` and crypto code. They depend on `lower_file` stored in eCryptfs inode-private state and call `kernel_read()/kernel_write()`.
- Risks: `ecryptfs_write()` mixes hole-filling, page-cache mutation, and encryption/writeback in one loop; correctness depends on `data_offset`, `num_bytes`, and page alignment. In the non-encrypted branch it passes `data_offset` as write size to `ecryptfs_write_lower_page_segment()`, which is worth scrutinizing because the helper’s size argument is per-page, not cumulative.
- Study notes: the exported `ecryptfs_write()` is not the file op write method; it is an internal helper that writes via upper page cache, then either encrypts whole folios or writes directly to the lower file.
