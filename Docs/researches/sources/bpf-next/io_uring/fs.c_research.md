# Research: sources/bpf-next/io_uring/fs.c

Source group: `group-003893-b369c7810bfa`
Grouped report: `Docs/researches/groups/group-003893-b369c7810bfa_research.md`

## `sources/bpf-next/io_uring/fs.c`
- Purpose: io_uring implementations for path-based filesystem ops: rename, unlink/rmdir, mkdir, symlink, and hard link.
- Important symbols: request-private structs for each op, prep/issue/cleanup triplets such as `io_renameat_prep()/io_renameat()/io_renameat_cleanup()`, and delayed filename acquisition via `delayed_getname*`.
- Dependencies/integration: uses VFS helper wrappers from `../fs/internal.h`, requires async execution (`REQ_F_FORCE_ASYNC`), and cleanup flags (`REQ_F_NEED_CLEANUP`) because filenames are held across preparation/issue boundaries.
- Risks/study notes: fixed-file mode is rejected for these path ops; prep carefully unwinds partially acquired filenames on error.
