# Research: sources/bpf-next/net/iucv/af_iucv.c

Source group: `group-004084-d75c0d6e1f7d`
Grouped report: `Docs/researches/groups/group-004084-d75c0d6e1f7d_research.md`

## `sources/bpf-next/net/iucv/af_iucv.c`
AF_IUCV socket protocol implementation for S390, supporting two transports: classic z/VM IUCV and HiperSockets framing over Ethernet. It implements socket lifecycle, bind/connect/listen/accept, send/recv, poll, shutdown, socket options, and transport callbacks.

Important symbols and configuration:
- `iucv_proto`, `iucv_sock_ops`, `iucv_sock_family_ops`, `afiucv_init/exit` register the family and protocol.
- `struct iucv_sock_list iucv_sk_list` is the global socket registry used for name-based lookup and incoming connection matching.
- The transport split is pervasive: `AF_IUCV_TRANS_IUCV` uses `pr_iucv->path_*` and message APIs, while `AF_IUCV_TRANS_HIPER` uses `struct af_iucv_trans_hdr` frames and `dev_queue_xmit`.
- Key helpers include `iucv_sock_close`, `iucv_sock_sendmsg`, `iucv_sock_recvmsg`, `iucv_callback_*` for classic IUCV, and `afiucv_hs_callback_*` plus `afiucv_hs_rcv` for HiperSockets.

Dependencies and integration role:
- Depends on the base IUCV interface (`pr_iucv`/`iucv_if`), S390/EBCDIC conversion helpers, network-device notifier callbacks, and socket core.
- Bridges high-level socket semantics to two backend transports with different flow-control and connection-establishment models.

Risks and study notes:
- Locking is dense: global socket-list rwlock, per-socket `lock_sock`, BH socket locking in callbacks, and message/backlog queue spinlocks.
- Flow control differs by transport: classic IUCV uses path message limits and completion callbacks; Hiper uses window advertisements and transmit notifications.
- Message representation is special: small payloads may ride in IPRMDATA with AF_IUCV-specific conventions for length encoding and shutdown markers.
- The code does many EBCDIC/ASCII conversions on IDs/names; those transformations are part of protocol correctness.
