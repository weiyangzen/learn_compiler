# Research: sources/bpf-next/net/x25/x25_subr.c

Source group: `group-004158-dbcbe5b0c60f`
Grouped report: `Docs/researches/groups/group-004158-dbcbe5b0c60f_research.md`

## `sources/bpf-next/net/x25/x25_subr.c`
- Purpose: shared protocol helpers for queue cleanup, ACK queue maintenance, frame construction, frame decoding, disconnect handling, and RX-buffer backpressure.
- Important symbols/config: `x25_write_internal()` builds control/call frames; `x25_decode()` classifies inbound frames and extracts sequence bits; `x25_disconnect()` tears down socket state; `x25_validate_nr()` and `x25_frames_acked()` maintain send-window bookkeeping.
- Dependencies/integration: foundational utility layer used by both inbound and outbound state machines.
- Risks/study notes: frame encode/decode branches on `neighbour->extended`; call user data is consumed/reset during call request/accept frame generation, so it behaves like a one-shot buffer.
