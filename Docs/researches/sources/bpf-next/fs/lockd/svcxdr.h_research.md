# Research: sources/bpf-next/fs/lockd/svcxdr.h

Source group: `group-003604-041b343ab1bb`
Grouped report: `Docs/researches/groups/group-003604-041b343ab1bb_research.md`

## `sources/bpf-next/fs/lockd/svcxdr.h`
- Purpose: inline helpers for decoding/encoding common NLM XDR primitives shared by server-side XDR code.
- Important symbols/config: `svcxdr_decode_stats`, `svcxdr_encode_stats`, `svcxdr_decode_string`, `svcxdr_decode_cookie`, `svcxdr_encode_cookie`, `svcxdr_decode_owner`, and `svcxdr_encode_owner`. The implementation hard-limits cookies to `NLM_MAXCOOKIELEN` and special-cases zero-length cookies by synthesizing a four-byte zero cookie.
- Dependencies/integration: built on `struct xdr_stream` helpers from SUNRPC and the NLM type definitions in `xdr.h`. Consumed by `xdr.c` and likely v4 XDR code generation wrappers.
- Risks: the comment notes protocol cookies may be up to 1024 bytes, but this implementation only accepts 32; owner objects allow up to `XDR_MAX_NETOBJ`, so downstream consumers must still size-check before copying.
- Study notes: `svcxdr_decode_string()` does not NUL-terminate; callers must use returned length. The HPUX empty-cookie quirk is explicitly encoded here, so it is protocol compatibility behavior, not accidental fallback.
