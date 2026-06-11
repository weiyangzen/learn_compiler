# Research: sources/bpf-next/fs/affs/namei.c

Source group: `group-003523-d999f4793834`
Grouped report: `Docs/researches/groups/group-003523-d999f4793834_research.md`

## `sources/bpf-next/fs/affs/namei.c`
Purpose: pathname, dentry, lookup, create/remove/link/rename, symlink creation, parent export, and NFS export glue for AFFS. Key symbols: case-folding helpers, `affs_hash_name()`, `affs_find_entry()`, `affs_lookup()`, `affs_create()/mkdir()/symlink()/link()/rename2()`, `affs_export_ops`, dentry ops.
Dependencies: name validation from `amigaffs.c`, directory hash-table mutation helpers, inode creation, and exportfs generic helpers. Integration role: namespace layer on top of AFFS hash-chained directories.
Risks: rename/xrename manually remove and reinsert headers with limited rollback; long-name handling truncates unless mount option forbids it, which affects lookup/hash semantics. Study notes: international mode swaps in alternate `toupper`/dentry ops; `d_fsdata` caches the real header block for links and faster later operations.
