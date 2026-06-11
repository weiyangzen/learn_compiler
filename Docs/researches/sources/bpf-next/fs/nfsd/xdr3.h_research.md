# Research: sources/bpf-next/fs/nfsd/xdr3.h

Source group: `group-003622-50e999d86499`
Grouped report: `Docs/researches/groups/group-003622-50e999d86499_research.md`

## `sources/bpf-next/fs/nfsd/xdr3.h`
Purpose: NFSv3-specific XDR request/response type layer. It extends the base XDR model with 64-bit offsets, stable write semantics, weak cache consistency data, access checks, commit, and ACL-related RPC shapes.

Important symbols/configuration: request structs like `nfsd3_sattrargs`, `nfsd3_accessargs`, `nfsd3_writeargs`, `nfsd3_createargs`, `nfsd3_commitargs`, `nfsd3_getaclargs`, `nfsd3_setaclargs`; result structs like `nfsd3_writeres`, `nfsd3_readdirres`, `nfsd3_fsinfores`, `nfsd3_commitres`, `nfsd3_getaclres`. `union nfsd3_xdrstore` and `NFS3_SVC_XDRSIZE` define request scratch sizing.

Dependencies/integration: builds on `xdr.h` and shares `svc_fh`, `xdr_stream`, `readdir_cd`, and ACL types. Function declarations mirror NFSv3 RPC procedures and drive the `vfs.c` entrypoints like read/write/create/rename/readdir/commit/statfs-style handlers.

Risks: many responses carry both status and post-op/WCC metadata, so partial-update semantics matter. `nfsd3_readdirres` includes a verifier and a `scratch` filehandle, which indicates more complex encoding/lifetime than NFSv2. ACL structures are pointer-heavy and require cleanup discipline outside this header.

Study notes: focus on how NFSv3 differs from `xdr.h`: 64-bit offsets, explicit write stability, commit verifier, and richer readdir/attr response metadata.
