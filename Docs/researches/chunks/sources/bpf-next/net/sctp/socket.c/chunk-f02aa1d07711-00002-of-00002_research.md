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
