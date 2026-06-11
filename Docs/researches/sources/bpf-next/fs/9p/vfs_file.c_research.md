# Research: sources/bpf-next/fs/9p/vfs_file.c

Source group: `group-003522-0047ed65553f`
Grouped report: `Docs/researches/groups/group-003522-0047ed65553f_research.md`

## `sources/bpf-next/fs/9p/vfs_file.c`
- Purpose: regular-file open/read/write/mmap/fsync/locking operations for 9P.
- Dependencies/integration: open path chooses between cloned fids and create-time fids, integrates FS-Cache, and switches between buffered netfs I/O and unbuffered/direct I/O based on per-fid mode bits. Risks/study notes: remote lock support is only fully implemented for dotl; writeback mounts may reopen write-only files as read-write to satisfy cache coherency.
