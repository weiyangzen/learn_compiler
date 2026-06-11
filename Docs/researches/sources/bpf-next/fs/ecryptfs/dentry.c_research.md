# Research: sources/bpf-next/fs/ecryptfs/dentry.c

Source group: `group-003562-6a4e9e358027`
Grouped report: `Docs/researches/groups/group-003562-6a4e9e358027_research.md`

## `sources/bpf-next/fs/ecryptfs/dentry.c`
- Purpose: eCryptfs dentry operations layer, mainly cache revalidation and lower-dentry lifetime handling.
- Important symbols/configuration: `ecryptfs_d_revalidate()` forwards revalidation to the lower dentry when it supports `DCACHE_OP_REVALIDATE`, rejects RCU lookup with `-ECHILD`, and refreshes upper inode attributes from the lower inode; `ecryptfs_d_release()` drops the lower dentry stored in `d_fsdata`; exported ops table is `ecryptfs_dops`.
- Dependencies: VFS dcache/name snapshot helpers, `fsstack_copy_attr_all()`, and inline lower-object accessors from `ecryptfs_kernel.h`.
- Integration role: installed as the default dentry ops in `main.c` so every eCryptfs dentry carries and manages its lower dentry reference.
- Risks: correctness depends on `d_fsdata` always containing a valid lower dentry reference; positive dentries with zero link count are invalidated aggressively.
- Study notes: `d_fsdata` is not opaque here; the entire stack depends on it being the lower dentry, which is set by helpers in the shared header and by lookup/interpose code in `inode.c`.
