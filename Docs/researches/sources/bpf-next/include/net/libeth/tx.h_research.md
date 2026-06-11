# Research: sources/bpf-next/include/net/libeth/tx.h

Source group: `group-003834-3d488ba2ccbd`
Grouped report: `Docs/researches/groups/group-003834-3d488ba2ccbd_research.md`

## `sources/bpf-next/include/net/libeth/tx.h`
Shared libeth transmit-completion abstractions: SQE type enum, completion record (`libeth_sqe`), private-space assertion macro, CQ poll parameter bundle, and inline completion logic for common cases plus an out-of-line fallback. It depends on skbuff and libeth common types; integration role is standardized DMA unmap/free/stats handling across skb, slab, XDP, and XSk transmit paths. Main risks are that the meaning of fields changes by `type`, and some types require external completion logic (`libeth_tx_complete_any`) rather than the inline fast path; study which producers populate `packets/bytes/nr_frags` and when NAPI vs non-NAPI consumption matters.
