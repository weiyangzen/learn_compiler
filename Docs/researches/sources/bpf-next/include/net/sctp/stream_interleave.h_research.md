# Research: sources/bpf-next/include/net/sctp/stream_interleave.h

Source group: `group-003839-8d41b4e9994c`
Grouped report: `Docs/researches/groups/group-003839-8d41b4e9994c_research.md`

## `sources/bpf-next/include/net/sctp/stream_interleave.h`
- Purpose: interface for SCTP interleaving/ndata stream processing.
- Important symbols: `struct sctp_stream_interleave` with callbacks for `(I-)DATA` creation/validation/delivery and `(I-)FORWARD-TSN` generation/handling, plus `sctp_stream_interleave_init()`.
- Dependencies/integration: plugs into `struct sctp_stream` and ULP/outqueue processing; RFC draft note indicates this is the strategy object for classic DATA vs interleaved I-DATA behavior.
- Risks: callback table spans both TX and RX paths, so mismatched initialization would affect fragmentation, numbering, delivery ordering, and forward TSN handling.
- Study notes: this is a behavior-vtable, not storage. Read it together with stream fields in `structs.h`.
