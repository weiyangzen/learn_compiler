# Research: sources/bpf-next/include/linux/nfs_fs_i.h

Source group: `group-003792-5472d9d177cb`
Grouped report: `Docs/researches/groups/group-003792-5472d9d177cb_research.md`

## `sources/bpf-next/include/linux/nfs_fs_i.h`
- Purpose: lock-owner info structs attached to file locks.
- Key symbols: `nfs_lock_info`, `nfs4_lock_info`.
- Dependencies/integration: used by file-locking paths to associate POSIX/NLM/NFSv4 ownership state.
- Risks/study notes: intentionally small adapter structs; details live in lock-state implementation.
