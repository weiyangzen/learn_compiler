# Research: sources/bpf-next/fs/pstore/inode.c

Source group: `group-003654-7c32b4f5f79d`
Grouped report: `Docs/researches/groups/group-003654-7c32b4f5f79d_research.md`

## `sources/bpf-next/fs/pstore/inode.c`
- Purpose: implements the `pstore` filesystem, representing backend records as persistent files under a single-root pseudo-fs.
- Important symbols: `records_list` tracking live dentries, `pstore_sb`, per-file payload wrapper `struct pstore_private`; file ops `pstore_file_operations`; filesystem context parsing for `kmsg_bytes`; record creation `pstore_mkfile()` and backend sweep `pstore_get_records()`.
- Dependencies/config: depends on core pstore types, seq_file for ftrace rendering, ramfs/simplefs helpers, fs_context mount API, and backend callbacks through `psinfo`.
- Integration role: user-visible layer for all pstore backends; on mount or backend registration it populates files from backend records and routes unlink to backend `erase()`.
- Risks: duplicate suppression is keyed by `(type,id,psi)` only; unlink/remove path must coordinate `records_list`, dentry lifetime, and backend erase under separate locks; filesystem is single-superblock global state.
- Study notes: file naming format is `type-backend-id[.enc.z]`; ftrace records are not raw reads but seq-formatted on demand, unlike other record types.
