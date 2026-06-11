# Research: sources/bpf-next/net/kcm/kcmsock.c

Source group: `group-004084-d75c0d6e1f7d`
Grouped report: `Docs/researches/groups/group-004084-d75c0d6e1f7d_research.md`

## `sources/bpf-next/net/kcm/kcmsock.c`
Main AF_KCM implementation. It creates KCM sockets and muxes, attaches TCP sockets as parser-backed psocks, routes complete messages from psocks to KCM sockets, and multiplexes KCM transmit queues onto available psocks.

Important symbols and configuration:
- Core types are `kcm_sock`, `kcm_psock`, and `kcm_mux`; object caches are `kcm_psockp` and `kcm_muxp`.
- RX path centers on `reserve_rx_kcm`, `kcm_rcv_strparser`, `kcm_queue_rcv_skb`, `unreserve_rx_kcm`, and `kcm_recvmsg`.
- TX path centers on `reserve_psock`, `kcm_write_msgs`, `psock_write_space`, `kcm_sendmsg`, `kcm_tx_work`, and `unreserve_psock`.
- Control plane includes `kcm_attach`, `kcm_unattach`, `kcm_ioctl` (`SIOCKCMATTACH`, `SIOCKCMUNATTACH`, `SIOCKCMCLONE`), `kcm_setsockopt/getsockopt` for `KCM_RECV_DISABLE`, and `kcm_release`.

Dependencies and integration role:
- Requires TCP lower sockets, `strparser`, BPF socket-filter programs, workqueues, and per-net registration.
- Implements a message-oriented socket family on top of stream sockets by having BPF determine message boundaries.

Risks and study notes:
- Concurrency is the main complexity: per-mux `lock` and `rx_lock`, lower-socket callback locking, KCM socket locking, workqueue callbacks, and lockless reads coordinated with memory barriers.
- RX fairness/backpressure is explicit: KCM sockets wait in `kcm_rx_waiters`, psocks can hold one ready message, and overflow falls back to `rx_hold_queue`.
- TX retries are not just transient `EAGAIN`; hard lower-socket send failures abort psocks to avoid framing desynchronization and then retry messages from the start.
- Partial `SOCK_SEQPACKET` send state is kept in `kcm->seq_skb`; message-fragment bookkeeping in `kcm_tx_msg` is important for follow-up reads.
