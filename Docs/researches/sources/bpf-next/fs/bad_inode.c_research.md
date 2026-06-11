# Research: sources/bpf-next/fs/bad_inode.c

Source group: `group-003527-f9383563b8be`
Grouped report: `Docs/researches/groups/group-003527-f9383563b8be_research.md`

## `sources/bpf-next/fs/bad_inode.c`
- Purpose: canonical “bad inode” fallback that turns all operations into `-EIO`.
- Key symbols: `bad_inode_ops`, `bad_file_ops`, `make_bad_inode()`, `is_bad_inode()`, `iget_failed()`.
- Dependencies/integration: used by filesystems when inode read/initialization fails; plugs into generic inode lifetime and export logic through `i_op`/`i_fop`.
- Risks/study notes: intentionally coarse-grained; `make_bad_inode()` resets mode/timestamps and clears xattr capability flags, so it is a terminal state rather than a recoverable marker.
