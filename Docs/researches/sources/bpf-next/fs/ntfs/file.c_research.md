# Research: sources/bpf-next/fs/ntfs/file.c

Source group: `group-003631-5264ad7f2529`
Grouped report: `Docs/researches/groups/group-003631-5264ad7f2529_research.md`

## `sources/bpf-next/fs/ntfs/file.c`
- Purpose: regular-file operations: open/release, read/write, fsync, mmap prep, setattr/getattr, ioctl, fallocate/punch/collapse/insert range, splice, and symlink/special-file inode ops tables.
- Important symbols: `ntfs_file_open()`, `ntfs_trim_prealloc()`, `ntfs_file_fsync()`, `ntfs_setattr()`, `ntfs_getattr()`, `ntfs_file_read_iter()`, `ntfs_file_write_iter()`, `ntfs_dio_write_iter()`, `ntfs_file_mmap_prepare()`, `ntfs_fallocate()`, `ntfs_ioctl()`, and exported ops tables `ntfs_file_ops`, `ntfs_file_inode_ops`, `ntfs_symlink_inode_operations`, `ntfs_special_inode_operations`.
- Dependencies: iomap for buffered/direct I/O and SEEK_HOLE/DATA, EA helpers for Unix metadata persistence, reparse handling for symlink targets, block-device discard/flush paths, and NTFS attribute/runlist allocation helpers.
- Integration role: this is the VFS-facing implementation for normal files. It bridges generic Linux I/O paths to NTFS-specific allocation, compression/sparse rules, metadata flushing, and filesystem ioctls.
- Risks: compressed/encrypted files are excluded from several paths (`setattr` size change, DIO, mmap write, fallocate variants), so feature coverage is intentionally partial. Write error recovery manually restores initialized/data size and can diverge if future write-side state grows. `ntfs_file_fsync()` is broad: it syncs parent indices and non-resident named attributes, so failures can come from more than the main data stream.
- Study notes: follow write flow in three branches: compressed non-resident via `ntfs_compress_write()`, non-resident direct I/O via `iomap_dio_rw()`, otherwise buffered iomap write. `ntfs_fallocate()` gates sparse-dependent operations and uses invalidate locking only for modes that structurally shift data.
