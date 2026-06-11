# Research: sources/bpf-next/fs/nfsd/nfs3proc.c

Source group: `group-003617-c93f6f50beb2`
Grouped report: `Docs/researches/groups/group-003617-c93f6f50beb2_research.md`

## `sources/bpf-next/fs/nfsd/nfs3proc.c`
- Purpose: dispatch-layer implementation of core NFSv3 procedures, translating RPC arguments into VFS/nfsd operations and assembling response state.
- Important symbols: `nfsd3_map_status()` rewrites internal/server-specific errors to NFSv3-visible ones; handlers cover all major ops (`getattr`, `setattr`, `lookup`, `read`, `write`, `create`, `mkdir`, `symlink`, `mknod`, `remove`, `rename`, `readdir`, `fsinfo`, `commit`, etc.); `nfsd_procedures3` and `nfsd_version3` register the RPC program.
- Dependencies/configuration: depends on `xdr3.h`, VFS-facing helpers (`nfsd_lookup`, `nfsd_create`, `nfsd_unlink`, `nfsd_readdir`, `nfsd_commit`), filecache (`nfsd_file_acquire_gc` for COMMIT), tracepoints, and filesystem magic constants for FSINFO/PATHCONF quirks.
- Integration role: main NFSv3 server front-end. It is above XDR decode/encode and below the VFS helper layer.
- Risks: many handlers cap payloads against `svc_max_payload()` and `rq_res.buflen`; wire-visible truncation and offset bounds checking live here. `nfsd3_create_file()` contains the exclusive-create verifier logic and must preserve stateless semantics correctly. READDIRPLUS explicitly rejects exports with `NFSEXP_NOREADDIRPLUS`.
- Study notes: follow three recurring patterns: copy/init filehandles, call a lower-level `nfsd_*` helper, then map status via `nfsd3_map_status()`. `COMMIT` is notable for using the filecache rather than a plain fh path.
