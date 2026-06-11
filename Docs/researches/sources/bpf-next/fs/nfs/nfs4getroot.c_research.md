# Research: sources/bpf-next/fs/nfs/nfs4getroot.c

Source group: `group-003612-6087c457c97d`
Grouped report: `Docs/researches/groups/group-003612-6087c457c97d_research.md`

## `sources/bpf-next/fs/nfs/nfs4getroot.c`
Purpose: small helper to fetch and validate the server root filehandle during server setup.

Important symbols/configuration:
- `nfs4_get_rootfh` allocates `nfs_fattr`, calls `nfs4_proc_get_rootfh`, verifies that the returned object is a directory, and copies `fsid` into `server->fsid`.

Dependencies:
- `nfs4_proc_get_rootfh` RPC implementation declared in `nfs4_fs.h`.
- `nfs_alloc_fattr` / `nfs_free_fattr`.

Integration role: used by `nfs4client.c` during `nfs4_server_common_setup` before capability probing and mount insertion.

Risks:
- Very small surface, but correctness matters because a non-directory root or wrong FSID poisons the rest of server setup.
- Error path relies on `fattr` allocation succeeding before validation can happen.

Study notes: this is a clean example of how higher-level setup code wraps one protocol call with minimal validation.
