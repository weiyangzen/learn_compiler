# Research: sources/bpf-next/net/9p/protocol.h

Source group: `group-004024-cb8645f78df3`
Grouped report: `Docs/researches/groups/group-004024-cb8645f78df3_research.md`

## `sources/bpf-next/net/9p/protocol.h`
- Purpose: internal declarations for the protocol marshaling layer.
- Important symbols: prototypes for `p9_msg_buf_size()`, `p9pdu_vwritef()`, `p9pdu_readf()`, `p9pdu_prepare()`, `p9pdu_finalize()`, `p9pdu_reset()`, `pdu_read()`.
- Dependencies: 9P client/fcall types from included translation units.
- Integration role: shared interface used by `client.c` and transport-side code within the subsystem.
- Risks: minimal; header is intentionally narrow.
- Study notes: no public UAPI here; this is subsystem-internal.
