# Research: sources/bpf-next/fs/lockd/nlm4xdr_gen.h

Source group: `group-003603-dc4c0c156c83`
Grouped report: `Docs/researches/groups/group-003603-dc4c0c156c83_research.md`

## `sources/bpf-next/fs/lockd/nlm4xdr_gen.h`
- Purpose: generated declarations for the NLMv4 server-side XDR helpers.
- Important symbols: prototypes for `nlm4_svc_decode_*` and `nlm4_svc_encode_*`; includes generated type definitions from `linux/sunrpc/xdrgen/nlm4.h`.
- Dependencies/configuration: regenerated from the XDR spec alongside `nlm4xdr_gen.c`.
- Integration role: internal interface for NLMv4 service dispatch code to call generated encoders/decoders.
- Risks: same regeneration/ABI caveat as the generated `.c`.
- Study notes: minimal logic; mainly useful to see which argument/result shapes are supported by the generated server marshaller.
