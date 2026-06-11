## `sources/bpf-next/net/sctp/socket.c`

**Purpose:** Implements much of the Linux SCTP socket-layer interface: bind/connect/listen/accept/sendmsg/recvmsg, socket option dispatch, address management, association lookup, peeloff, polling, sndbuf/rmem accounting, and transport traversal helpers. This chunk covers the main syscall-facing control plane and data send/receive paths for SCTP sockets.

**Important symbols/configuration:**
- Socket lifecycle/API: `sctp_bind`, `sctp_connect`, `sctp_inet_connect`, `sctp_close`, `sctp_shutdown`, `sctp_accept`, `sctp_disconnect`, `sctp_init_sock`, `sctp_destroy_sock`.
- Send/receive: `sctp_sendmsg`, `sctp_sendmsg_parse`, `sctp_sendmsg_to_asoc`, `sctp_recvmsg`, `sctp_skb_recv_datagram`, `sctp_msghdr_parse`.
- Association/address lookup: `sctp_id2assoc`, `sctp_addr_id2transport`, `sctp_verify_addr`, `sctp_sockaddr_af`.
- Multi-homing / ASCONF: `sctp_bindx_add`, `sctp_bindx_rem`, `sctp_send_asconf_add_ip`, `sctp_send_asconf_del_ip`, `sctp_asconf_mgmt`, `sctp_setsockopt_auto_asconf`.
- Socket option dispatchers: `sctp_setsockopt`, `sctp_getsockopt`, plus many per-option helpers for SCTP RFC/API options.
- Port binding: `sctp_get_port_local`, `sctp_get_port`, `sctp_put_port`, `sctp_bucket_create`, `sctp_bucket_destroy`, `sctp_autobind`.
- Accounting/wakeup: `sctp_set_owner_w`, `sctp_wfree`, `sctp_sock_rfree`, `sctp_wait_for_sndbuf`, `sctp_write_space`, `sctp_data_ready`, `sctp_poll`.
- BPF-relevant visible hook: `sctp_bpf_bypass_getsockopt`, which bypasses BPF getsockopt handling for peeloff and connectx3-style options.

**Dependencies:** This file is deeply tied to Linux networking internals: `struct sock`, `sk_buff`, socket wait queues, RCU, rhashtable walking, per-net SCTP sysctls, LSM hooks such as `security_sctp_bind_connect`, and SCTP core objects from `<net/sctp/sctp.h>`, `<net/sctp/sm.h>`, and `<net/sctp/stream_sched.h>`. It also depends on IPv4/IPv6 protocol-family callbacks through `struct sctp_af` and SCTP PF-specific operations.

**Integration role:** This is the SCTP protocol implementation’s socket boundary. It translates user-visible socket calls and SCTP socket options into endpoint, association, transport, stream scheduler, AUTH, ASCONF, PR-SCTP, PMTUD, and notification behavior. It also exports traversal/introspection helpers such as `sctp_get_sctp_info`, `sctp_for_each_endpoint`, `sctp_transport_lookup_process`, and `sctp_transport_traverse_process` for other kernel components.

**Risks and sharp edges:**
- User ABI handling is extensive: many `setsockopt`/`getsockopt` paths validate `optlen`, legacy struct sizes, compat structs, packed sockaddr arrays, and flexible data lengths. Bugs here can become ABI regressions or memory-safety issues.
- Address parsing walks packed IPv4/IPv6 sockaddr buffers using family-specific lengths; malformed lengths or unsupported families are consistently rejected, but these paths are security-sensitive.
- Locking is mixed: socket locks, BH-disabled spinlocks, RCU, rhashtable iterators, and refcount holds are all used. Association migration/peeloff and transport traversal are especially sensitive to lifetime races.
- Send buffer accounting depends on skb destructors and `destructor_arg` carrying `struct sctp_chunk *`; mismatched ownership or missing release paths would affect memory accounting and wakeups.
- Several options mutate defaults, current associations, future associations, or all associations depending on `assoc_id`; studying those sentinel values is necessary before changing behavior.
- Some paths intentionally preserve deprecated ABI forms, e.g. integer `SCTP_MAXSEG`/`SCTP_MAX_BURST` and `struct sctp_assoc_value` delayed-ack compatibility.

**Study notes:** Start with `sctp_setsockopt` and `sctp_getsockopt` as dispatch maps, then follow one option helper at a time. For data flow, trace `sctp_sendmsg_parse` → association lookup/creation → `sctp_sendmsg_to_asoc` → `sctp_primitive_SEND`; receive flow is `sctp_recvmsg` → `sctp_skb_recv_datagram` → ulpevent ancillary-data emission. For socket state, compare UDP-style, TCP-style, and peeled-off `UDP_HIGH_BANDWIDTH` handling, since many branches depend on `sctp_style()` and association id semantics.
