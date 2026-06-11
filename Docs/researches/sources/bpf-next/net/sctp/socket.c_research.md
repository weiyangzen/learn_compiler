# Research: sources/bpf-next/net/sctp/socket.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/net/sctp/socket.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/net/sctp/socket.c/chunk-f02aa1d07711-00001-of-00002_research.md` |
| 2 | 262144-271122 | `Docs/researches/chunks/sources/bpf-next/net/sctp/socket.c/chunk-f02aa1d07711-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-f02aa1d07711-00001-of-00002`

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

### Chunk 2: `chunk-f02aa1d07711-00002-of-00002`

## `sources/bpf-next/net/sctp/socket.c`

This chunk covers SCTP socket wait helpers, socket/association migration during `accept()` or peeloff-style handoff, and the protocol operation tables that register SCTP with the kernel socket layer. The first visible block is the tail of an earlier wait routine for association establishment; it shows the common pattern here: sleep on a wait queue, recheck shutdown/error/state, translate timeout vs refusal vs interrupt into Linux errno values, and drop the association reference on exit.

Important symbols and configuration:
- `sctp_wait_for_accept(struct sock *sk, long timeo)`: waits on `sk_sleep(sk)` until the endpoint association list `ep->asocs` becomes non-empty, or until the socket stops listening, is shut down, a signal arrives, or timeout expires.
- `sctp_wait_for_close(struct sock *sk, long timeout)`: waits for `sctp_sk(sk)->ep->asocs` to drain before close completes.
- `sctp_skb_set_owner_r_frag(struct sk_buff *skb, struct sock *sk)`: recursively reassigns receive-side ownership across an skb and all fragments, which matters because SCTP messages may span fragmented skb chains.
- `sctp_sock_migrate(...)`: the core handoff path. It restores `newsp->ep`, links `newsk` into the bind hash, duplicates bind addresses, initializes auto-ASCONF state, moves matching receive and partial-delivery queues from `oldsk` to `newsk`, updates skb ownership, migrates the association, updates TX chunk ownership, and sets the new socket state (`SCTP_SS_CLOSED` with `RCV_SHUTDOWN` or `SCTP_SS_ESTABLISHED`).
- `struct proto sctp_prot`: registers the IPv4 SCTP socket operations (`close`, `accept`, `sendmsg`, `recvmsg`, `setsockopt`, `getsockopt`, hashing, memory accounting, user-copy window via `useroffset`/`usersize`, etc.).
- `#if IS_ENABLED(CONFIG_IPV6)`: enables `sctp_v6_init_sock`, `sctp_v6_destruct_sock`, and `struct proto sctpv6_prot`, the IPv6 protocol table. The v6 table mainly reuses SCTP handlers but changes object sizing and `ipv6_pinfo_offset`.

Dependencies and integration role:
- Depends heavily on generic kernel socket primitives: wait queues, `lock_sock`/`release_sock`, `schedule_timeout`, `signal_pending`, skb queue operations, and bind-hash insertion.
- Depends on SCTP-specific association/endpoint helpers such as `sctp_bind_addr_dup`, `sctp_auto_asconf_init`, `sctp_assoc_migrate`, `sctp_clear_pd`, `sctp_for_each_rx_skb`, and `sctp_for_each_tx_datachunk`.
- Integration-wise, this is the bridge between SCTP association semantics and Linux socket semantics: it turns association lifecycle events into blocking behavior, socket state, queue ownership, and protocol registration visible to the rest of the networking stack.

Risks and sharp edges visible in this chunk:
- `sctp_sock_migrate()` performs several stateful steps before all failure points are past. In particular, bind-hash insertion happens before `sctp_bind_addr_dup()` can fail, so correctness depends on unseen caller cleanup paths handling partially initialized `newsk`.
- Queue migration is subtle around partial delivery (`pd_mode`, `pd_lobby`); mishandling could strand skb ownership or leave delivery state split across sockets.
- The recursive fragment-owner reassignment in `sctp_skb_set_owner_r_frag()` is easy to overlook but required to keep socket memory accounting and skb ownership consistent after migration.
- Locking/race handling is explicit: the function locks `newsk` before association migration to force newly arriving packets onto backlog and avoid races with old-socket backlog processing. This is a concurrency-sensitive path worth studying carefully.
- `sctp_wait_for_accept()` returns different errno values for “not listening/shutdown” (`-EINVAL`), interrupt, and timeout (`-EAGAIN`), so callers must preserve that distinction.

Study notes:
- Read this chunk as two themes: “blocking behavior” and “ownership transfer.” The wait helpers explain how SCTP maps association readiness onto socket waits; `sctp_sock_migrate()` explains how SCTP maps one association onto a dedicated socket.
- The `proto` tables are effectively the ABI surface into the Linux socket layer. The `useroffset`/`usersize` fields are especially relevant when studying what part of the socket structure is exposed to generic user-copy helpers.
- For follow-up in adjacent code, the natural next targets are the callers of `sctp_sock_migrate()` and the earlier establishment-wait helper whose tail appears at the top of this chunk.
