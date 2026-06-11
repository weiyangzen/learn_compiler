# Research: sources/bpf-next/fs/nfsd/nfs4xdr_gen.h

Source group: `group-003620-ca2d04ea740c`
Grouped report: `Docs/researches/groups/group-003620-ca2d04ea740c_research.md`

## `sources/bpf-next/fs/nfsd/nfs4xdr_gen.h`
- Purpose: public interface for the generated NFSv4.1 XDR helpers used by `fs/nfsd`.
- Important symbols: function declarations for the encode/decode helpers mentioned above; includes generated type universe via `<linux/sunrpc/xdrgen/nfs4_1.h>`.
- Dependencies: requires generic XDR infrastructure (`<linux/sunrpc/xdr.h>`, `_defs.h`, `_builtins.h`) and Linux basic types.
- Integration role: bridges hand-written server code and generated serializers, keeping most spec-derived type signatures out of `nfs4xdr.c`.
- Configuration/ABI relevance: because the prototypes expose concrete generated typedefs like `fattr4_open_arguments`, `aclmodel4`, and `posixacetag4`, any regen that changes those types or names is a compile-time ABI event inside the kernel tree.
- Risks: very small file, but it is a synchronization point between generated code and manual callers; stale generated headers would break or subtly desynchronize `nfs4xdr.c` feature handling.
- Study notes: read together with `nfs4xdr_gen.c`; this file tells you exactly which generated entry points the manual code is expected to depend on.
