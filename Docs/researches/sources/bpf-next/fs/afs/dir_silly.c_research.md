# Research: sources/bpf-next/fs/afs/dir_silly.c

Source group: `group-003524-13ebfbec8547`
Grouped report: `Docs/researches/groups/group-003524-13ebfbec8547_research.md`

## `sources/bpf-next/fs/afs/dir_silly.c`
- **Purpose:** Handles AFS “silly rename” for unlinking files that are still open, mirroring NFS-style delayed deletion.
- **Key symbols:** `afs_sillyrename()`, `afs_do_silly_rename()`, `afs_silly_iput()`, `afs_do_silly_unlink()`, and the two operation tables `afs_silly_rename_operation` / `afs_silly_unlink_operation`.
- **Dependencies/integration:** Uses normal rename/remove RPCs through `fs_operation.c` and `fsclient.c`, edits cached directories through `dir_edit.c`, and relies on dentry lifecycle hooks from `dir.c` (`afs_d_iput()`).
- **Risks/study notes:** Correctness depends on dentry alias races, preserving `DCACHE_NFSFS_RENAMED`, and retaining `dvnode->silly_key` until final cleanup. `-ERESTARTSYS` during rename is treated conservatively by dropping dentries because the server-side outcome may be unknown.
