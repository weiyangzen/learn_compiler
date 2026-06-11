# Research: sources/bpf-next/net/sctp/stream_interleave.c

Source group: `group-004139-6f9252bd517f`
Grouped report: `Docs/researches/groups/group-004139-6f9252bd517f_research.md`

## `sources/bpf-next/net/sctp/stream_interleave.c`
Purpose: SCTP message interleaving implementation for I-DATA/I-FORWARD-TSN (RFC 8260 style). It replaces SSN-based ordering with MID/FSN-based reassembly, ordered delivery, unordered delivery, and partial-delivery handling.

Important symbols/configuration: `sctp_make_idatafrag_empty()`, `sctp_chunk_assign_mid()`, `sctp_validate_idata()`, `sctp_ulpevent_idata()`, the `sctp_intl_*` reassembly/ordering helpers, and the two `struct sctp_stream_interleave` vtables `sctp_stream_interleave_0` and `_1`. `sctp_stream_interleave_init()` selects mode from `asoc->peer.intl_capable`.

Dependencies: uses `ulpqueue` queues (`reasm`, `reasm_uo`, `lobby`), stream MID accessors like `sctp_mid_peek/next/skip`, standard `sctp_make_reassembled_event()`, `sctp_enqueue_event()`, peer TSN map, and partial-delivery configuration from `sctp_sk(...)->pd_point`.

Integration role: provides the per-association stream-interleave operations table consumed by the wider SCTP stack for chunk construction, validation, data delivery, FORWARD-TSN handling, and reneging.

Risks: ordered and unordered paths are duplicated with separate state (`mid/fsn/pd_mode` vs `mid_uo/fsn_uo/pd_mode_uo`), so bugs can diverge. Reassembly ordering depends on sorted insertion by `(stream, mid, fsn)` and careful handling of `FIRST/MIDDLE/LAST` fragments. `sctp_generate_iftsn()` uses a fixed 10-entry skip array, so larger abandon sets are chunked implicitly by early break.

Study notes: compare `_0` vs `_1` vtables first; then read the receive path `sctp_ulpevent_idata()` and the I-FWD-TSN path `sctp_handle_iftsn()`. The main conceptual shift from classic SCTP is that delivery order is per-stream MID, not per-stream SSN/TSN.
