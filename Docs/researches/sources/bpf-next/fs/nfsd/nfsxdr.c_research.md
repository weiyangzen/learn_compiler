# Research: sources/bpf-next/fs/nfsd/nfsxdr.c

Source group: `group-003621-e621f6c7ea4b`
Grouped report: `Docs/researches/groups/group-003621-e621f6c7ea4b_research.md`

## `sources/bpf-next/fs/nfsd/nfsxdr.c`
- Purpose: NFSv2 XDR codec implementation for knfsd. It decodes RPC arguments into internal structs and encodes NFSv2 replies, attributes, directory entries, filehandles, and payload-backed results.
- Important symbols: `svcxdr_decode_fhandle`, `svcxdr_encode_fattr`, `svcxdr_decode_sattr`, `nfssvc_decode_*` argument decoders, `nfssvc_encode_*` result encoders, `nfssvc_encode_entry`, `nfssvc_encode_nfscookie`, and release helpers for FH-owning responses.
- ABI relevance: this file directly defines wire-format behavior for NFSv2. `nfs_ftypes[]` maps Unix mode classes to protocol file types; `svcxdr_encode_fattr()` computes protocol-visible `fsid`, truncates symlink sizes to `NFS_MAXPATHLEN`, and uses `lease_get_mtime()` for encoded mtime.
- Decode behavior: validates names (`0 < len <= NFS_MAXNAMLEN`, no `'\0'` or `'/'`), parses legacy `sattr` fields with special handling for “set time to now” Sun convention, bounds write payloads by `NFS_MAXDATA`, and stores opaque write/read segments in XDR subsegments/pages instead of copying.
- Encode behavior: READ/READLINK/READDIR responses encode page-backed payloads via `svcxdr_encode_opaque_pages` and call `svc_encode_result_payload()` so the RPC layer tracks payload length separately from head iovec length.
- Dependencies: uses `vfs.h`, `xdr.h`, `auth.h`, and helpers from `nfsd.h`/`nfsfh.h`; response structures and procedure table hookups live in other files.
- Risks: this is strict protocol code, so field sizing/order and legacy compatibility rules are brittle. The filesystem-id selection inside `svcxdr_encode_fattr()` depends on `fsid_source(fhp)`, so filehandle/export configuration leaks into wire-visible stat data.
- Study notes: pair this with `nfsproc.c`. `nfsproc.c` chooses operations; `nfsxdr.c` shows exactly how v2 callers see arguments/results on the wire.
