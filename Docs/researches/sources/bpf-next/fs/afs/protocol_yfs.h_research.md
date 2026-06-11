# Research: sources/bpf-next/fs/afs/protocol_yfs.h

Source group: `group-003525-bbc9052775a2`
Grouped report: `Docs/researches/groups/group-003525-bbc9052775a2_research.md`

## `sources/bpf-next/fs/afs/protocol_yfs.h`
- Purpose: YFS-specific protocol constants and wire-format structures.
- Important symbols/configuration: YFS service IDs, CM and FS opcodes, `yfs_xdr_u64`, `yfs_xdr_vnode`, `yfs_xdr_YFSFid`, status/volsync/callback/store status structs, lock-type enum, and YFS capability bits; helpers `xdr_to_u64()` / `u64_to_xdr()`.
- Dependencies: networking byte-order helpers and consumers in YFS client paths.
- Integration role: ABI surface for marshalling/unmarshalling YFS RPCs and service upgrade/probing decisions.
- Risks: wire structs are `__packed`; callers must preserve layout and endian conversions exactly; YFS and AFS capability bits overlap but are not interchangeable at the service-ID layer.
- Study notes: read with `rxrpc.c` and any YFS RPC issuers; this file captures the on-wire contract rather than policy.
