# Research: sources/bpf-next/fs/ocfs2/dcache.h

Source group: `group-003640-fa5feafd395d`
Grouped report: `Docs/researches/groups/group-003640-fa5feafd395d_research.md`

## `sources/bpf-next/fs/ocfs2/dcache.h`
Declares the dcache-facing OCFS2 lock wrapper `struct ocfs2_dentry_lock` and the exported helpers/ops from `dcache.c`. The struct couples parent directory block number, inode ref, and `ocfs2_lock_res`, making it the per-dentry anchor for cluster coherency. Integration role is narrow but important: VFS dentry ops and rename/lookup code use this header to attach, move, and drop lock state. Study note: `d_fsdata` consumers must agree on whether it currently stores a generation number or a `struct ocfs2_dentry_lock *`.
