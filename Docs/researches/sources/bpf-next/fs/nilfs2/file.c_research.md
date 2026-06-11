# Research: sources/bpf-next/fs/nilfs2/file.c

Source group: `group-003623-3ff888401341`
Grouped report: `Docs/researches/groups/group-003623-3ff888401341_research.md`

## `sources/bpf-next/fs/nilfs2/file.c`
- Purpose/integration: regular-file operations beyond generic helpers, mainly `fsync` and mmap write-fault handling.
- Key symbols/deps: `nilfs_sync_file()` drives `nilfs_construct_segment()` / `nilfs_construct_dsync_segment()` then `nilfs_flush_device()`. `nilfs_page_mkwrite()` ensures hole filling happens inside a NILFS transaction and waits for writeback because log checksumming requires stable data. `nilfs_file_operations` and `nilfs_file_inode_operations` bind these hooks.
- Risks/study notes: mmap write faults can return `SIGBUS` near full-disk and `-EFAULT` to force retry if mapping state changed. The explicit writeback wait in `page_mkwrite` is noteworthy: it is stronger than many filesystems because NILFS log validity depends on checksummed data blocks.
