# Research: sources/bpf-next/fs/ext4/file.c

Source group: `group-003570-09e68ec79afb`
Grouped report: `Docs/researches/groups/group-003570-09e68ec79afb_research.md`

## `sources/bpf-next/fs/ext4/file.c`
- Purpose: implements ext4 regular-file operations for read, write, mmap, open/release, llseek, and splice, with special handling for DIO, DAX, and atomic writes.
- Important symbols/configuration: `ext4_should_use_dio`, `ext4_dio_read_iter`, `ext4_dio_write_iter`, `ext4_buffered_write_iter`, `ext4_dax_*`, `ext4_file_open`, `ext4_llseek`; compile-time DAX paths are guarded by `CONFIG_FS_DAX`. Atomic write handling checks `IOCB_ATOMIC` against `s_awu_min` / `s_awu_max`.
- Dependencies: VFS/iomap/dax APIs, journaling (`ext4_journal_start`, orphan add/del), unwritten extent conversion, quota, fscrypt, fsverity, and ext4 iomap ops. It also depends on ext4 inode state such as inline-data eligibility and `i_disksize`.
- Integration role: this is the main bridge from generic VFS file operations into ext4-specific allocation, journaling, orphan-list safety, and DAX/DIO semantics. `ext4_file_operations` and `ext4_file_inode_operations` expose these hooks to the rest of the filesystem.
- Risks: lock-mode switching in `ext4_dio_write_checks` is subtle; correctness depends on distinguishing overwrite vs extending I/O and aligned vs unaligned writes. DIO fallback into buffered I/O must preserve direct-I/O semantics by flushing/invalidation. Orphan-list handling around extending writes is another failure-sensitive area.
- Study notes: the write path is layered: generic checks -> choose buffered/DIO/DAX -> maybe orphan add -> I/O -> unwritten extent conversion -> inode-size/orphan cleanup. The comments around shared vs exclusive inode locking are especially important.
