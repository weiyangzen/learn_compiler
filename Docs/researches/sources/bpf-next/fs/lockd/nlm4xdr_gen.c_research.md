# Research: sources/bpf-next/fs/lockd/nlm4xdr_gen.c

Source group: `group-003603-dc4c0c156c83`
Grouped report: `Docs/researches/groups/group-003603-dc4c0c156c83_research.md`

## `sources/bpf-next/fs/lockd/nlm4xdr_gen.c`
- Purpose: generated server-side XDR encode/decode implementation for NLMv4 service procedures.
- Important symbols: many `xdrgen_decode_*` / `xdrgen_encode_*` helpers for protocol types; exported service wrappers like `nlm4_svc_decode_nlm4_lockargs()` and `nlm4_svc_encode_nlm4_res()`.
- Dependencies/configuration: generated from `Documentation/sunrpc/xdr/nlm4.x`; depends on `nlm4xdr_gen.h`, `linux/sunrpc/xdrgen/*`, and service-side SunRPC types (`svc_rqst`).
- Integration role: unlike the handwritten client XDR files, this supplies server-side marshaling glue for svc handlers, including share and notify message types not shown in the handwritten client path.
- Risks: generated code is ABI-sensitive and should not be hand-edited; union switching on network-byte-order enum values is easy to misread; string length enforcement comes from generated guards.
- Study notes: compare with `clnt4xdr.c`: same protocol family, but this file targets svc-side request/response objects and covers a broader set of message types.
