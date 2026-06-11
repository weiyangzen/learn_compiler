# Research: sources/bpf-next/fs/nfsd/nfs4xdr_gen.c

Source group: `group-003620-ca2d04ea740c`
Grouped report: `Docs/researches/groups/group-003620-ca2d04ea740c_research.md`

## `sources/bpf-next/fs/nfsd/nfs4xdr_gen.c`
- Purpose: auto-generated XDR encode/decode helpers from `Documentation/sunrpc/xdr/nfs4_1.x`; it supplies typed wrappers for a small subset of NFSv4.1 structures used by hand-written `nfs4xdr.c`.
- Important symbols: exported helpers include `xdrgen_decode_fattr4_open_arguments`, `xdrgen_decode_fattr4_time_deleg_access`, `xdrgen_decode_fattr4_time_deleg_modify`, `xdrgen_decode_aclmodel4`, `xdrgen_decode_aclscope4`, `xdrgen_decode_posixacetag4`, `xdrgen_decode_posixaceperm4`, plus matching encoders.
- Behavior: enum decoders perform strict switch-based validation before assigning values; array/bitmap/string helpers are thin loops around generic `xdr_stream_*` or `xdrgen_*` primitives.
- Dependencies: relies on `<linux/sunrpc/svc.h>` and generated type definitions from `nfs4xdr_gen.h` / `<linux/sunrpc/xdrgen/nfs4_1.h>`.
- Integration role: `nfs4xdr.c` uses these helpers to avoid hand-maintaining certain structured attr encodings, especially open-arguments advertisement, delegated time attrs, and POSIX ACL extension enums.
- Generated nature matters: header comment explicitly says manual edits are lost; regeneration cadence is tied to the XDR spec timestamp embedded in the file.
- Risks: array decode helpers trust `ptr->count` against storage defined by the generated struct layout, so correctness depends on the spec-derived type bounds in the included generated headers; if spec generation changes but manual call sites in `nfs4xdr.c` do not, protocol support can silently drift.
- Study notes: treat this as machine-generated serialization glue, not business logic. The useful review target is which generated functions are actually called from `nfs4xdr.c`, and whether their enum acceptance sets match the manual bitmask advertising there.
