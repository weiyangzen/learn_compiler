## `sources/bpf-next/fs/nfsd/nfs4xdr.c`
- Purpose: core NFSv4 server-side XDR layer for `nfsd`; it decodes compound requests into `nfsd4_op` state, encodes operation results back onto an `xdr_stream`, and mediates many protocol-version/feature gates in one place.
- Important symbols: `nfsd_suppattrs` defines per-minor-version advertised attrs; `nfsd4_dec_ops[]` and `nfsd4_enc_ops[]` are the main opcode dispatch tables; `nfsd4_decode_compound()` and `nfsd4_encode_operation()` are the request/response orchestration points; `nfsd4_encode_fattr4()` is the main attribute encoder with `nfsd4_enc_fattr4_encode_ops[]` as its attribute dispatch table.
- Decode-side helpers: `svcxdr_tmpalloc`, `svcxdr_dupstr`, and `svcxdr_savemem` manage per-compound temporary storage, especially when decoded data sits in unstable scratch space; many decoders validate protocol ranges early (`check_filename`, enum range checks, bitmap parsing, attr length checks).
- Feature/config split: `CONFIG_NFSD_V4_SECURITY_LABEL`, `CONFIG_NFSD_V4_POSIX_ACLS`, and `CONFIG_NFSD_PNFS` materially change accepted attrs/opcodes and emitted results; unsupported features are usually decoded as `nfserr_notsupp`, ignored, or stripped from attr bitmaps depending on RFC behavior.
- Dependencies: tightly coupled to Linux VFS/stat/xattr/ACL/security APIs, sunrpc XDR helpers, NFSv4 state/session/delegation code, export lookup, pNFS layout ops, and generated helpers from `nfs4xdr_gen.h`.
- Integration role: this file is the protocol boundary between raw RPC/XDR transport and internal `nfsd` operation handlers. It also sizes replies (`nfsd4_max_reply`, `svc_reserve_auth`, splice/read handling), controls replay-cache behavior, and serializes stateowner replay payloads.
- Notable protocol behavior: compound decode clamps op count to `NFSD_MAX_OPS_PER_COMPOUND`; illegal or out-of-range ops become `OP_ILLEGAL`; v4.1+ disables DRC caching for compounds with sessions; READ/READ_PLUS can use splice or page-backed encoding paths; `READDIR` handles `RDATTR_ERROR` specially per-entry.
- Attr handling: `nfsd4_decode_fattr4()` accepts only writable attrs and parses Linux-backed subsets; `nfsd4_encode_fattr4()` dynamically drops attrs unsupported by filesystem/export/runtime state, including birth time, ACLs, security labels, and POSIX ACL extensions.
- Xattr handling: v4.2 `GETXATTR`/`SETXATTR`/`LISTXATTRS`/`REMOVEXATTR` are implemented here; `nfsd4_vbuf_from_vector()` and `nfsd4_vbuf_to_stream()` bridge large non-contiguous XDR payloads to linear kernel xattr APIs, with explicit user-prefix filtering.
- Risks: very high surface area and many manual length/accounting checks mean dispatch-table drift, attr bitmap mismatches, or forgetting cleanup/truncation paths can cause protocol regressions; large xattr copies and ACL/security-label parsing are memory-sensitive; generated enum/attr helpers must stay synchronized with manually maintained opcode/attr tables.
- Study notes: read this in layers: compound framing, per-op decode/encode tables, attribute encode/decode paths, then special cases (`READ`, `READDIR`, xattrs, sessions, pNFS). Track where errors are mapped or downgraded (`nfsd4_map_status`, `RDATTR_ERROR`, absent-fs handling) because many RFC quirks are encoded there.

## `sources/bpf-next/fs/nfsd/nfs4xdr_gen.c`
- Purpose: auto-generated XDR encode/decode helpers from `Documentation/sunrpc/xdr/nfs4_1.x`; it supplies typed wrappers for a small subset of NFSv4.1 structures used by hand-written `nfs4xdr.c`.
- Important symbols: exported helpers include `xdrgen_decode_fattr4_open_arguments`, `xdrgen_decode_fattr4_time_deleg_access`, `xdrgen_decode_fattr4_time_deleg_modify`, `xdrgen_decode_aclmodel4`, `xdrgen_decode_aclscope4`, `xdrgen_decode_posixacetag4`, `xdrgen_decode_posixaceperm4`, plus matching encoders.
- Behavior: enum decoders perform strict switch-based validation before assigning values; array/bitmap/string helpers are thin loops around generic `xdr_stream_*` or `xdrgen_*` primitives.
- Dependencies: relies on `<linux/sunrpc/svc.h>` and generated type definitions from `nfs4xdr_gen.h` / `<linux/sunrpc/xdrgen/nfs4_1.h>`.
- Integration role: `nfs4xdr.c` uses these helpers to avoid hand-maintaining certain structured attr encodings, especially open-arguments advertisement, delegated time attrs, and POSIX ACL extension enums.
- Generated nature matters: header comment explicitly says manual edits are lost; regeneration cadence is tied to the XDR spec timestamp embedded in the file.
- Risks: array decode helpers trust `ptr->count` against storage defined by the generated struct layout, so correctness depends on the spec-derived type bounds in the included generated headers; if spec generation changes but manual call sites in `nfs4xdr.c` do not, protocol support can silently drift.
- Study notes: treat this as machine-generated serialization glue, not business logic. The useful review target is which generated functions are actually called from `nfs4xdr.c`, and whether their enum acceptance sets match the manual bitmask advertising there.

## `sources/bpf-next/fs/nfsd/nfs4xdr_gen.h`
- Purpose: public interface for the generated NFSv4.1 XDR helpers used by `fs/nfsd`.
- Important symbols: function declarations for the encode/decode helpers mentioned above; includes generated type universe via `<linux/sunrpc/xdrgen/nfs4_1.h>`.
- Dependencies: requires generic XDR infrastructure (`<linux/sunrpc/xdr.h>`, `_defs.h`, `_builtins.h`) and Linux basic types.
- Integration role: bridges hand-written server code and generated serializers, keeping most spec-derived type signatures out of `nfs4xdr.c`.
- Configuration/ABI relevance: because the prototypes expose concrete generated typedefs like `fattr4_open_arguments`, `aclmodel4`, and `posixacetag4`, any regen that changes those types or names is a compile-time ABI event inside the kernel tree.
- Risks: very small file, but it is a synchronization point between generated code and manual callers; stale generated headers would break or subtly desynchronize `nfs4xdr.c` feature handling.
- Study notes: read together with `nfs4xdr_gen.c`; this file tells you exactly which generated entry points the manual code is expected to depend on.

## `sources/bpf-next/fs/nfsd/nfscache.c`
- Purpose: implements the duplicate reply cache (DRC) for `nfsd`, used to detect retransmitted RPC calls and either drop, replay, or newly process them.
- Important symbols: `struct nfsd_drc_bucket` is the per-bucket lock/RB-tree/LRU container; `nfsd_cache_lookup()` is the hot-path lookup/insert decision point; `nfsd_cache_update()` finalizes cache entries after reply encoding; `nfsd_reply_cache_scan()` is the shrinker reclaim path.
- Data structures: entries are keyed by RPC/NFS identity plus a weak checksum (`xid`, proc, addr, port, protocol, version, arg length, checksum); each bucket uses an RB-tree for lookup and an oldest-first LRU list for expiry/pruning.
- Capacity logic: `nfsd_cache_size_limit()` sizes the cache from low memory with a hard cap of `256k` entries; `nfsd_hashsize()` chooses a power-of-two bucket count from `TARGET_BUCKET_SIZE`.
- Dependencies: uses sunrpc transport/request state, Linux shrinker API, slab/vmalloc allocators, address helpers, checksumming, and `nfsd_net` stats/counters/tracepoints.
- Integration role: this is below protocol-specific XDR but above transport retries. `nfs4xdr.c` influences cache policy via `ntli_cachetype`; successful cached replies are appended directly into the reply `xdr_stream`.
- Security/correctness behavior: secure replies are not replayed to insecure requests (`RQ_SECURE` check); `nfsd_cache_csum()` hashes only the leading request header bytes up to `RC_CSUMLEN`, helping distinguish same-`xid` payload mismatches without full payload storage.
- Reply forms: cached results are either status-only (`RC_REPLSTAT`) or copied reply buffers (`RC_REPLBUFF`); oversized or failed encodes fall back to `RC_NOCACHE`.
- Risks: cache key equality ultimately uses `memcmp` over the packed key struct, so struct layout and initialization discipline matter; partial checksuming is intentionally weak and depends on other key fields; memory accounting spans both entry objects and copied reply buffers, so unlink/free ordering must stay correct.
- Study notes: follow the lifecycle `lookup -> INPROG -> update -> DONE -> replay/prune`. The concurrency model is bucket-local spinlocks plus deferred freeing outside the lock; that pattern is the main thing to verify when auditing changes here.
