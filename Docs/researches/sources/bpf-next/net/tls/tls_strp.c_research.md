# Research: sources/bpf-next/net/tls/tls_strp.c

Source group: `group-004152-7a8bdef1dee1`
Grouped report: `Docs/researches/groups/group-004152-7a8bdef1dee1_research.md`

## `sources/bpf-next/net/tls/tls_strp.c`
- Purpose: TLS record stream-parser glue over TCP receive queues. It assembles record boundaries, switches between direct queue view and copy mode, and notifies TLS RX when a full record is ready.
- Important symbols/config: `tls_strparser`, `strp->anchor`, `msg_ready`, `copy_mode`, `mixed_decrypted`; workqueue `tls_strp_wq`; entry points `tls_strp_data_ready()`, `tls_strp_msg_load()`, `tls_strp_msg_done()`.
- Dependencies: uses TCP queue inspection (`tcp_inq`, `tcp_recv_skb`, `tcp_read_sock`, `tcp_read_done`), TLS header sizing via `tls_rx_msg_size()`, and RX completion callback `tls_rx_msg_ready()`.
- Integration role: sits between raw TCP skb delivery and TLS decryption in `tls_sw.c`; it guarantees that RX code sees one full TLS record at a time, even when queue layout or device-decryption state is inconvenient.
- Risks: ownership transitions are subtle. Copy mode, detached message handling, and async work scheduling must preserve skb/page lifetimes and decrypted/not-decrypted consistency. Queue-shape validation (`tls_strp_check_queue_ok`) is a correctness gate.
- Study notes: start from `tls_strp_check_rcv()` and compare the fast path (`tls_strp_load_anchor_with_queue`) against fallback copy paths (`tls_strp_read_copy`, `tls_strp_copyin_skb`).
