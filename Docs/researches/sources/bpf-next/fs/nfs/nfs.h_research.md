# Research: sources/bpf-next/fs/nfs/nfs.h

Source group: `group-003611-96cd19a35b71`
Grouped report: `Docs/researches/groups/group-003611-96cd19a35b71_research.md`

## `sources/bpf-next/fs/nfs/nfs.h`
Small internal interface for versioned NFS submodules. It defines `struct nfs_subversion` with pointers to the module owner, filesystem type, RPC version table, RPC ops, super ops, and xattr handlers, plus registration/refcount helpers (`find_nfs_version`, `register_nfs_version`, etc.). Dependencies are generic fs, SUNRPC scheduling, and `nfs_xdr.h`. Integration role: the module/plugin boundary used by `nfs2super.c`, `nfs3super.c`, and mount/version selection code. Risks/study notes: this is the indirection layer that lets common code dispatch to NFSv2/v3/v4 implementations.
