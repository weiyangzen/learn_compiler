# Research: sources/bpf-next/drivers/net/ethernet/chelsio/inline_crypto/chtls/chtls_io.c

Source group: `group-002440-9d680bc1e50f`
Grouped report: `Docs/researches/groups/group-002440-9d680bc1e50f_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/inline_crypto/chtls/chtls_io.c`
- Purpose: data-plane send/receive implementation for Chelsio TLS TOE sockets.
- Important symbols: `send_tx_flowc_wr()` emits flow-control WRs; `tls_copy_ivs()`, `tls_copy_tx_key()`, and `tls_tx_data_wr()` build TLS transmit WRs; `chtls_push_frames()` drains the socket TX queue into hardware; `chtls_sendmsg()` is the main TX entry point; `chtls_recvmsg()` and `chtls_pt_recvmsg()` implement plain and TLS-record-aware receive.
- Dependencies: Linux TCP send/receive machinery, skb fragment/page management, TLS per-record metadata, and `chtls_hw.c`’s key state.
- Integration role: this file replaces normal TCP socket I/O methods in `chtls_main.c`’s custom `proto`, translating stream operations into offloaded WR/CPL sequences.
- Risks: skb mutation is subtle, especially the temporary `nr_frags` adjustment for IV DSGL handling; WR-credit accounting is spread across immediate vs SGL paths; the TLS receive path queues a synthetic TLS header skb and payload skb separately and depends on matching `hdr_len`/`rcvpld` bookkeeping.
- Study notes: the TX path is easiest to follow as `sendmsg -> skb queueing -> chtls_tcp_push -> chtls_push_frames -> make_tx/make_tlstx_data_wr`. On RX, distinguish “TLS header skb” from “TLS payload skb”.
