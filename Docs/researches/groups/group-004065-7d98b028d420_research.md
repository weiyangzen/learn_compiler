## `sources/bpf-next/net/ipv4/inet_connection_sock.c`
- Purpose: shared connection-oriented INET socket support for bind/ephemeral port allocation, listen/accept queues, request socket lifecycle, child socket setup, timers, and route setup for request/accepted sockets.
- Important symbols: `inet_rcv_saddr_equal()` and helpers implement dual-stack wildcard/address matching; `inet_sk_get_local_port_range()` merges netns ephemeral range with per-socket `IP_LOCAL_PORT_RANGE`; `inet_csk_find_open_port()` and `inet_csk_get_port()` drive odd-port biased autobind and bind bucket creation; `inet_csk_accept()` / `inet_csk_wait_for_connect()` manage accept queue dequeueing.
- Request-socket path: `inet_reqsk_alloc()`, `inet_reqsk_clone()`, `reqsk_timer_handler()`, `inet_csk_reqsk_queue_hash_add()`, `inet_csk_complete_hashdance()`, and `inet_csk_listen_stop()` handle SYN-RECV request allocation, retransmit timeout, reuseport migration, accept-queue insertion, and shutdown cleanup.
- Dependencies and integration: tightly coupled to `inet_hashtables`, `request_sock`, reuseport groups, TCP state constants, IPv4 routing (`ip_route_output_flow()`), `xfrm`, and conditional IPv6 logic behind `CONFIG_IPV6`.
- Concurrency and risks: heavy lock/RCU choreography around `bhash`/`bhash2`, timer ownership, and request migration; wildcard address comparison is subtle for v4-mapped IPv6 and `IPV6_V6ONLY`; bind conflict behavior depends on `sk_reuse`, `sk_reuseport`, UID matching, and time-wait state.
- Study notes: the file is a central control plane for listener sockets; the fast path is encoded in `fastreuse`/`fastreuseport` bucket state, while failure paths mostly guard against stale request ownership, closed reuseport groups, and inconsistent bind hash state.

## `sources/bpf-next/net/ipv4/inet_diag.c`
- Purpose: AF_INET/AF_INET6 SOCK_DIAG implementation for querying, dumping, and optionally destroying INET sockets over netlink.
- Important symbols: `inet_diag_lock_handler()` dynamically loads or references protocol-specific `inet_diag_handler`s; `inet_diag_msg_common_fill()` and `inet_diag_msg_attrs_fill()` serialize core socket identity and attributes; `inet_sk_diag_fill()` builds the per-socket diagnostic netlink message including timers, memory info, congestion control, and protocol-specific info.
- Filtering: `inet_diag_bc_run()` executes bytecode filters over a compact `inet_diag_entry`; `inet_diag_bc_audit()` validates filter structure, operand sizes, and privileged operations such as mark matching.
- Dependencies and configuration: uses `sock_diag`, netlink dump APIs, protocol handler table `inet_diag_table`, BPF socket storage diagnostics, cgroup/classid fields, and conditional IPv6 / cgroup config blocks.
- Integration role: acts as a generic dispatcher while delegating protocol-specific detail to registered handlers via `dump`, `dump_one`, `idiag_get_info`, `idiag_get_aux`, and `destroy`.
- Risks and study notes: bytecode validation is security-sensitive; handler module lifetime is protected with `try_module_get()`/`module_put()`; dump sizing can retry via `cb->min_dump_alloc` when BPF storage attrs exceed the current skb capacity.

## `sources/bpf-next/net/ipv4/inet_fragment.c`
- Purpose: generic fragment-queue infrastructure shared by IPv4/IPv6 reassembly users, including queue storage, hashing, timers, destruction, and reassembly helpers.
- Important symbols: `struct ipfrag_skb_cb` stores fragment-run metadata in `skb->cb`; `fragrun_create()` / `fragrun_append_to_last()` build rb-tree “runs” of adjacent fragments; `ip_frag_ecn_table` encodes RFC 3168 ECN merge/drop outcomes.
- Queue lifecycle: `inet_frags_init()` / `inet_frags_fini()` manage slab lifetime; `fqdir_init()`, `fqdir_pre_exit()`, and `fqdir_exit()` manage per-net fragment directories and asynchronous teardown; `inet_frag_find()` looks up or creates queues through `rhashtable`.
- Reassembly helpers: `inet_frag_queue_insert()` enforces duplicate/overlap rules, `inet_frag_reasm_prepare()` normalizes the chosen head skb, and `inet_frag_reasm_finish()` walks the rb-tree/runs to build the final frag_list or coalesce payload.
- Dependencies and integration: depends on timers, workqueues, RCU, `rhashtable`, skb frag-list manipulation, generic fragment memory accounting, and protocol-specific constructor/destructor hooks supplied by callers.
- Risks and study notes: shutdown correctness depends on `fqdir->dead`, delayed free work, and `rcu_barrier()`; memory accounting is spread across queue-object size and skb `truesize`; overlap handling intentionally drops whole datagrams while duplicates are ignored.

## `sources/bpf-next/net/ipv4/inet_hashtables.c`
- Purpose: generic INET bind/listen/established hash-table management, listener lookup, reuseport selection, source-port binding for connect, and per-net hash allocation.
- Important symbols: `inet_ehashfn()` / `sk_ehashfn()` compute established-hash keys; `inet_bind_bucket_create()` / `inet_bind2_bucket_create()` manage port and port+local-address buckets; `inet_bind_hash()` and `inet_put_port()` attach/detach sockets from bind tables.
- Lookup paths: `__inet_lookup_listener()` searches `lhash2` with exact local address then `INADDR_ANY`, optionally after BPF `sk_lookup`; `__inet_lookup_established()` searches the nulls-based ehash with retry-on-move logic.
- Connect path: `__inet_hash_connect()` implements ephemeral port selection with RFC 6056-style perturbation, parity selection, reserved-port skipping, established-socket collision checks, and bind2 bucket creation before final ehash insertion.
- Dependencies and integration: tied to `inet_connection_sock`, reuseport infrastructure, BPF socket lookup, IPv6 hash helpers, local-port-range logic, time-wait recycling, and per-net `inet_hashinfo`.
- Risks: correctness depends on RCU/nulls-list restart rules, bind-hash plus bind2 lock ordering, sentinel `fastreuse == -1` state for connect-bound buckets, and careful rollback when late allocation fails after partial hash insertion.
- Study notes: this file is the address/port indexing core for both passive and active IPv4/IPv6 transport sockets; the `bhash2` split is especially important for address-sensitive bind conflict handling and later source-address updates.

## `sources/bpf-next/net/ipv4/inet_timewait_sock.c`
- Purpose: generic TIME_WAIT socket management, including hashdance from full socket to timewait socket, bind-hash participation, timer scheduling, and netns purge.
- Important symbols: `inet_twsk_bind_unhash()` detaches TIME_WAIT entries from bind/bind2 buckets; `inet_twsk_hashdance_schedule()` publishes the new timewait socket into ehash and bind owners; `inet_twsk_alloc()` clones the minimal connection identity needed for TIME_WAIT handling.
- Timer path: `tw_timer_handler()` calls `inet_twsk_kill()`, while `__inet_twsk_schedule()` arms or rearms expiry and updates TIME_WAIT statistics/counters.
- Dependencies and integration: relies on `inet_hashtables`, TCP destruction helpers, bind bucket ownership lists, per-protocol timewait slabs, and `psp_twsk_init()`.
- Concurrency risks: refcount publication is deliberate (`tw_refcnt` set after initialization, before RCU publication); `inet_twsk_deschedule_put()` takes the ehash lock specifically to synchronize against the small window between publication and timer arm.
- Study notes: the file preserves bound-port visibility for TIME_WAIT sockets by keeping them in bind hash owners, which matters for later uniqueness checks and reuse decisions.

## `sources/bpf-next/net/ipv4/inetpeer.c`
- Purpose: long-lived peer cache keyed by address, storing per-peer metrics and rate-limit state independently of routes.
- Important symbols: `inet_peer_base_init()` initializes the RB-tree container; `inet_initpeers()` sizes the global threshold from RAM; `inet_getpeer()` performs a seqlock-assisted lockless lookup with fallback to write-locked insertion and opportunistic GC.
- GC policy: `inet_peer_gc()` removes zero-ref peers based on adaptive TTL between `inet_peer_minttl` and `inet_peer_maxttl`, with more aggressive pruning once `inet_peer_threshold` is reached.
- Dependencies and integration: used by IPv4 code that wants stable peer state such as fragment-distance tracking and ICMP rate limiting; uses `secure_seq` headers, RB trees, seqlocks, refcounts, and RCU freeing.
- Risks: lookup can race writers and must retry via `read_seqretry`; GC uses `refcount_dec_if_one()` so only unshared entries are reclaimed; TTL/load heuristics are global tunables rather than protocol-local policy.
- Study notes: `inet_peer_xrlim_allow()` is a generic token-bucket limiter stored on the peer object, not a route object, so different subsystems can implicitly share suppression state.

## `sources/bpf-next/net/ipv4/ip_forward.c`
- Purpose: IPv4 forwarding fast path from routed ingress skb to forwarded egress skb.
- Important symbols: `ip_exceeds_mtu()` decides DF/PMTU failure with awareness of original-fragment size, `ignore_df`, and GSO validation; `ip_forward()` performs policy, TTL, route, strict-source-route, ICMP redirect, and netfilter forwarding logic; `ip_forward_finish()` finalizes options and sends via `dst_output()`.
- Dependencies and integration: consumes routing state from `skb_rtable()`, forwarding xfrm policy, netfilter `NF_INET_FORWARD`, ICMP error generation, and optional switchdev L3 offload marker handling.
- Control-flow details: TTL is checked before route-forward validation and decremented only after `skb_cow()` succeeds; PMTU failure emits `ICMP_FRAG_NEEDED`; router-alert packets may short-circuit into `ip_call_ra_chain()`.
- Risks: forwarding mutates packets in place, so the `skb_cow()` boundary is critical; strict-route and DF handling are correctness-sensitive; `sysctl_ip_fwd_update_priority` can rewrite skb priority from TOS.
- Study notes: this file is deliberately short because most policy and output work is delegated to routing, xfrm, netfilter, and option-processing helpers.

## `sources/bpf-next/net/ipv4/ip_fragment.c`
- Purpose: IPv4-specific fragment reassembly built on `inet_fragment.c`, including queue keying, timeout behavior, overlap handling, sysctls, and per-net fragment directory setup.
- Important symbols: `struct ipq` extends `inet_frag_queue` with ECN state, largest DF fragment, ingress ifindex, peer RID tracking, and peer pointer; `ip_defrag()` is the public enqueue/reassemble entry; `ip_check_defrag()` is a lightweight “defrag if needed” helper for callers with generic skb input.
- Reassembly path: `ip_find()` hashes by `{saddr,daddr,user,vif,id,protocol}`; `ip_frag_queue()` validates offsets, trims payload, inserts into the generic queue, tracks `FIRST_IN`/`LAST_IN`/`meat`, and triggers `ip_frag_reasm()` once complete.
- Timeout and policy: `ip_expire()` kills timed-out queues, optionally rebuilds routing for the first fragment, and conditionally emits `ICMP_EXC_FRAGTIME`; `frag_expire_skip_icmp()` suppresses ICMP in selected defrag users.
- Configuration and integration: per-net sysctls include `ipfrag_high_thresh`, `ipfrag_low_thresh`, `ipfrag_time`, and `ipfrag_max_dist`; integration depends on `inetpeer` for distance-based stale-queue detection and on `inet_frag` for storage/teardown.
- Risks and study notes: overlaps kill the whole queue, duplicates are dropped, and “too far” detection can reset a queue mid-stream; `max_df_size` feeds PMTU-aware re-fragmentation behavior by deciding when the reassembled skb should carry DF and `IPSKB_FRAG_PMTU`.

## `sources/bpf-next/net/ipv4/ip_gre.c`
- Purpose: IPv4 GRE tunnel driver covering plain GRE, `gretap`, and ERSPAN, including receive demux, transmit encapsulation, netlink configuration, and per-net tunnel registries.
- Important symbols: `gre_rcv()` parses GRE and dispatches to `ipgre_rcv()` or `erspan_rcv()`; `__gre_xmit()` builds GRE headers and calls generic tunnel transmit; `ipgre_xmit()`, `gre_tap_xmit()`, and `erspan_xmit()` are device transmit entry points; `ipgre_tunnel_ctl()` and netlink parameter parsers translate user config into `ip_tunnel` state.
- Configuration model: supports fixed-endpoint tunnels and `collect_md` flow-based tunnels; ERSPAN versions 0/1/2 have different header rules and metadata validation; optional UDP encapsulation is set up through `ip_tunnel_encap_setup()`.
- Dependencies and integration: deeply tied to generic `ip_tunnel` helpers, GRE header helpers, metadata dst, rtnetlink link ops, ICMP error propagation, multicast join/leave support under `CONFIG_NET_IPGRE_BROADCAST`, and conditional IPv6 ICMP-to-ICMPv6 translation.
- Risks: GRE/IP-tunnel flag translation is easy to get wrong; collect-metadata mode imposes constraints on link type and netlink attrs; offload/GSO support is reduced when sequence or checksum+encap combinations are active; receive-side matching depends on outer addresses, device, flags, and key.
- Study notes: the file multiplexes three related device families but keeps most heavy lifting in shared tunnel code; `gretap_fb_dev_create()` shows the internal path for creating an unrestricted flow-based GRE tap device.

## `sources/bpf-next/net/ipv4/ip_input.c`
- Purpose: IPv4 ingress path from L2 receive into routing, defragmentation, protocol delivery, and batched list receive.
- Important symbols: `ip_rcv_core()` validates the IPv4 header, checksum, total length, trims padding, resets `IPCB`, and detaches socket ownership; `ip_rcv_finish_core()` handles early demux, routing, option processing, and multicast/broadcast sanity; `ip_local_deliver()` defragments local-delivery fragments then runs `NF_INET_LOCAL_IN`.
- Protocol delivery: `ip_protocol_deliver_rcu()` runs raw sockets first, checks xfrm policy for non-`no_policy` protocols, invokes protocol handlers via indirect call, and supports handler-requested resubmission with a new protocol number.
- Fast-path features: `tcp_v4_early_demux()` and `udp_v4_early_demux()` can attach `skb->sk` and cached `rx_dst`; `ip_extract_route_hint()` / `ip_list_rcv_finish()` batch packets sharing dst to reduce repeated work.
- Dependencies and integration: tied to raw sockets, xfrm, netfilter prerouting/local-in, routing, `ip_options`, defrag, L3 master devices, and transport protocol dispatch tables.
- Risks: skb sharing/orphaning rules are subtle; early-demux depends on transport header pullability and only runs for non-fragment packets; L2 multicast frames with unicast IPv4 dst can be dropped under device policy.
- Study notes: this is the main IPv4 receive pipeline, with `ip_rcv()` for single skb and `ip_list_rcv()` for list processing; routing, option handling, and protocol dispatch are intentionally factored into separate helpers.

## `sources/bpf-next/net/ipv4/ip_options.c`
- Purpose: IPv4 option construction, compilation/validation, echoing for replies, per-fragment sanitization, forwarding updates, and source-route receive handling.
- Important symbols: `ip_options_build()` writes compiled options into an outgoing header and fills RR/TS/source-route fields; `__ip_options_compile()` parses and validates raw option bytes, records offsets in `struct ip_options`, and may update in-skb options when routing context is available.
- Reply/transform helpers: `__ip_options_echo()` builds response options from received options; `ip_options_fragment()` turns non-copied options into NOPs for fragments; `ip_options_undo()` reverses local mutations applied during compile/build.
- Receive/forward path: `ip_forward_options()` updates RR/TS/SRR fields during forwarding and recomputes checksum if changed; `ip_options_rcv_srr()` walks strict/loose source route hops via route lookups and sets `srr_is_hit`/`nexthop`.
- Dependencies and integration: uses routing helpers, ICMP parameter-problem reporting, `fib_compute_spec_dst()`, address-type checks, and optional CIPSO validation; several option types require `CAP_NET_RAW` when originating raw options.
- Risks and study notes: all pointer arithmetic is bounds-sensitive and errors are reported through ICMP with byte offsets; source-route handling mutates headers in place and is gated by device policy in the caller; privileged-option checks make this file partly a policy boundary, not just a parser.
