# Research: sources/bpf-next/include/linux/nfs_xdr.h

Source group: `group-003792-5472d9d177cb`
Grouped report: `Docs/researches/groups/group-003792-5472d9d177cb_research.md`

## `sources/bpf-next/include/linux/nfs_xdr.h`
- Purpose: major NFS client/server XDR-facing struct and RPC operation declaration header.
- Key symbols: `nfs_fattr`, `nfs_fsinfo`, `nfs_fsstat`, huge families of RPC arg/result structs for v2/v3/v4/v4.2, `nfs_pgio_header`, `nfs_commit_data`, `nfs_rpc_ops`, XDR helpers.
- Dependencies/integration: ties together protocol versions, RPC marshaling, pNFS, ACL/xattr/layout/copy ops, page I/O, and server capability discovery.
- Risks/study notes: this is one of the most ABI-sensitive internal headers; many structs embed wire-format assumptions, version-specific conditionals, and callback hooks that must match XDR encoders/decoders exactly.
