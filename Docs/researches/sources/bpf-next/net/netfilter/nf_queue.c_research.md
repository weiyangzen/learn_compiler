# Research: sources/bpf-next/net/netfilter/nf_queue.c

Source group: `group-004111-753dc8b0a530`
Grouped report: `Docs/researches/groups/group-004111-753dc8b0a530_research.md`

## `sources/bpf-next/net/netfilter/nf_queue.c`
Purpose: Core packet queuing path for Netfilter `NFQUEUE`. It packages an skb plus hook-state metadata into `nf_queue_entry`, preserves routing/socket/device references, and hands it to the registered queue backend.

Important symbols/configuration:
- `nf_queue_handler`: single global RCU-protected backend registration point.
- `nf_register_queue_handler()` / `nf_unregister_queue_handler()`: export the modular queue backend interface.
- `nf_queue_entry_get_refs()` / `nf_queue_entry_release_refs()` / `nf_queue_entry_free()`: lifetime management for socket/device references, including bridge physdev refs.
- `nf_ip_saveroute()` / `nf_ip6_saveroute()`: capture reroute keys for local-out IPv4/IPv6 packets.
- `__nf_queue()`: allocates and populates `nf_queue_entry`, forces dst retention, saves routing context, and calls `qh->outfn(entry, queuenum)`.
- `nf_queue()`: top-level verdict handler; maps `NF_VERDICT_QBITS`, handles queue-bypass, and frees skb on hard failure.

Dependencies:
- Netfilter internal structures from `nf_internals.h`.
- Backend contract `struct nf_queue_handler` with `outfn` and `nf_hook_drop`.
- Routing/socket helpers: `skb_dst_force`, `skb_sk_is_prefetched`, `sock_edemux`, `dev_hold/dev_put`, bridge helpers.

Integration role:
- This is infrastructure beneath nfnetlink_queue or any other queue backend; it does not implement userspace transport itself.
- It bridges normal hook verdict processing and deferred reinjection via `nf_reinject()` handled elsewhere.

Risks:
- Refcount correctness is central; failure to acquire or release socket/device refs would cause leaks or use-after-free.
- Queue semantics degrade to drop when no handler is registered unless `NF_VERDICT_FLAG_QUEUE_BYPASS` is set.
- Route snapshotting only captures some local-out fields; consumers must understand reroute expectations.

Study notes:
- Read this with the definition of `struct nf_queue_entry` and reinjection logic for the full lifecycle.
- The `skb_sk_is_prefetched()` path is subtle: it upgrades unrefcounted socket ownership before queueing.
