# Research: sources/bpf-next/net/sctp/inqueue.c

Source group: `group-004136-196c6ad5688f`
Grouped report: `Docs/researches/groups/group-004136-196c6ad5688f_research.md`

## `sources/bpf-next/net/sctp/inqueue.c`
Purpose: per-association/endpoint inbound chunk queue, converting queued skbs/bundles into chunk-by-chunk state-machine consumables.

- `sctp_inq_init()` sets up `in_chunk_list`, `in_progress`, and a work item used as a direct callback holder rather than scheduled work.
- `sctp_inq_push()` appends a received chunk, drops immediately if receiver is dead, updates per-association `ipackets`, and invokes the top-half handler via `q->immediate.func()` synchronously.
- `sctp_inq_pop()` is the core parser. It advances within bundled packets, handles `head_skb` / frag-list / GSO-marked SCTP frames, restores control block fields for frag children, computes `chunk_hdr`/`chunk_end`, marks `singleton`, `end_of_packet`, or `pdiscard`, and returns one logical chunk at a time.
- `sctp_inq_peek()` exposes the next chunk header only when the current packet still has another valid chunk.
- Dependencies: skb fragment chaining, GSO SCTP metadata, `SCTP_INPUT_CB`, list primitives, and SCTP chunk lifetime helpers.
- Integration role: this is the bridge between low-level packet reception and higher-level SCTP state-machine chunk processing.
- Risks: `q->immediate.func` must be installed before push traffic arrives; malformed chunk lengths fall through into `pdiscard`/drop behavior later; GSO “cover letter” handling is easy to get wrong because the real payload may live entirely in `frag_list`.
- Study notes: the distinction between `chunk->skb`, `chunk->head_skb`, and `queue->in_progress` is central to understanding bundled-chunk iteration.
