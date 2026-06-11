# Research: sources/bpf-next/fs/qnx6/dir.c

Source group: `group-003654-7c32b4f5f79d`
Grouped report: `Docs/researches/groups/group-003654-7c32b4f5f79d_research.md`

## `sources/bpf-next/fs/qnx6/dir.c`
- Purpose: implements directory iteration and name lookup helpers for QNX6, including long-filename support stored in a separate longfile tree.
- Important symbols: `qnx6_readdir()`, `qnx6_dir_longfilename()`, `qnx6_find_ino()`, `qnx6_longname()`, checksum helper `qnx6_lfile_checksum()`.
- Dependencies/config: relies on pagecache/folio reads, `QNX6_SB(sb)->longfile`, mount option `MMI_FS`, and endian helpers from `qnx6.h`.
- Integration role: decodes short directory entries inline and resolves long-name references through the dedicated longfilename inode tree.
- Risks: longfilename entries require `de_size == 0xff`; checksum mismatches are only logged for non-MMI filesystems; lookup is linear with a rotating start hint.
- Study notes: the split between directory entry and long-name payload is the most important on-disk format detail in this file.
