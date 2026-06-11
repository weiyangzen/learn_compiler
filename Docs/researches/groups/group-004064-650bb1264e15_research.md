## `sources/bpf-next/net/ipv4/fib_trie.c`
- Purpose: IPv4 FIB implementation using an LC-trie/LPC-trie variant for route storage, longest-prefix lookup, insertion/deletion, route dumping, notifier emission, and `/proc` introspection.
- Important symbols: `struct key_vector` is the core trie node/leaf shape; `struct tnode` adds parent/child metadata; `struct trie` is table state; `fib_table_lookup()`, `fib_table_insert()`, `fib_table_delete()`, `resize()/inflate()/halve()/collapse()` are the core algorithms; `fib_find_alias()` defines alias ordering by suffix length, table id, DSCP, and priority.
- Dependencies/config: heavy use of RTNL + RCU split ownership (`node_parent` vs `node_parent_rcu`, `get_child` vs `get_child_rcu`); optional stats under `CONFIG_IP_FIB_TRIE_STATS`; procfs views under `CONFIG_PROC_FS`; notifier integration via `call_fib4_notifier(s)` and route netlink export via `fib_dump_info()` / `rtmsg_fib()`.
- Integration role: backs `struct fib_table->tb_data` for IPv4 routing tables, cooperates with `fib_info`, `fib_alias`, nexthop selection, route cache flushing, hardware offload flag updates, and per-net FIB table iteration.
- Risks/study notes: the resize path is the hardest part to reason about because it rewrites trie topology under RTNL while relying on RCU for readers; suffix-length propagation (`slen`) is central to longest-prefix backtracking; alias replacement/deletion has notifier side effects and rollback paths; memory reclamation is intentionally throttled by `sysctl_fib_sync_mem` to avoid excessive `synchronize_net()` cost.

## `sources/bpf-next/net/ipv4/fou_bpf.c`
- Purpose: exposes unstable TC-BPF kfuncs for setting and reading FOU/GUE encapsulation metadata attached to `skb` tunnel state.
- Important symbols: `struct bpf_fou_encap` carries UDP source/destination ports; `enum bpf_fou_encap_type` selects FOU vs GUE; `bpf_skb_set_fou_encap()` and `bpf_skb_get_fou_encap()` are the only helpers; `register_fou_bpf()` publishes them for `BPF_PROG_TYPE_SCHED_CLS`.
- Dependencies/config: depends on `skb_tunnel_info()` and BTF kfunc registration (`BTF_KFUNCS_START`, `register_btf_kfunc_id_set()`); intended to be used after `bpf_skb_set_tunnel_key()` on collect-metadata tunnel devices.
- Integration role: gives TC programs a narrow control surface to steer `ipip` collect-metadata encapsulation into FOU/GUE without adding stable UAPI.
- Risks/study notes: `set` fails if tunnel metadata is missing or not TX-mode, but an unknown `type` silently sets `TUNNEL_ENCAP_NONE`; it only fills ports/type and conditionally ORs checksum flag, so callers must understand existing `info->encap` state; `get` returns ports only, not type/flags.

## `sources/bpf-next/net/ipv4/fou_core.c`
- Purpose: core Foo-over-UDP / Generic UDP Encapsulation implementation, covering decapsulation, GRO/GSO, generic-netlink control plane, tunnel header construction, and module/per-net lifecycle.
- Important symbols: `struct fou` stores per-socket state; `struct fou_cfg` is parsed control-plane config; receive handlers `fou_udp_recv()` and `gue_udp_recv()` decapsulate traffic; GRO paths are `fou_gro_receive()` / `gue_gro_receive()` and completion helpers; builders `__fou_build_header()` / `__gue_build_header()` support transmit encapsulation.
- Dependencies/config: uses UDP tunnel socket infrastructure, `struct ip_tunnel_encap_ops`, generic netlink (`fou_nl_family` + generated ops), per-net storage via `fou_net_id`, optional IP-tunnel registration under `CONFIG_NET_FOU_IP_TUNNELS`, and BPF helper registration via `register_fou_bpf()`.
- Integration role: sits between UDP sockets and tunnel protocols, both consuming inbound FOU/GUE packets and providing outbound encapsulation services to tunnel devices and collect-metadata flows.
- Risks/study notes: parsing is branchy and version-sensitive, especially GUE v0/v1 and remote-checksum extensions; GRO/GSO code depends on precise checksum/header offset handling; socket identity is matched by `fou_cfg_cmp()`, so netlink add/del/get semantics are tightly coupled to socket bind state; `fou_release()` removes sockets from the per-net list and releases UDP tunnel sockets asynchronously via RCU-backed state.

## `sources/bpf-next/net/ipv4/fou_nl.c`
- Purpose: auto-generated generic-netlink policy and operation table for the FOU family.
- Important symbols: `fou_nl_policy[]` validates attributes like `FOU_ATTR_PORT`, `FOU_ATTR_AF`, `FOU_ATTR_IPPROTO`, peer/local addresses, and ifindex; `fou_nl_ops[]` maps `FOU_CMD_ADD/DEL/GET` to `fou_nl_*` handlers.
- Dependencies/config: generated from `Documentation/netlink/specs/fou.yaml`; uses standard netlink/generic-netlink policy macros including exact-length IPv6 validation.
- Integration role: consumed by `fou_core.c` through `fou_nl_family.small_ops` and `policy`.
- Risks/study notes: marked “do not edit directly”; validation flags intentionally disable strict/dump validation, so most semantic checks are deferred to `parse_nl_config()` in `fou_core.c`.

## `sources/bpf-next/net/ipv4/fou_nl.h`
- Purpose: auto-generated internal header for the FOU generic-netlink interface.
- Important symbols: exports `fou_nl_policy`, `fou_nl_ops`, and the `fou_nl_add_doit()`, `fou_nl_del_doit()`, `fou_nl_get_doit()`, `fou_nl_get_dumpit()` prototypes.
- Dependencies/config: tied to `uapi/linux/fou.h` and generic-netlink headers; regeneration is driven by the same YNL source spec as `fou_nl.c`.
- Integration role: compile-time contract between generated netlink definitions and `fou_core.c`.
- Risks/study notes: small file, but it is the authoritative declaration point for the generated control-plane ABI wiring inside the kernel tree.

## `sources/bpf-next/net/ipv4/gre_demux.c`
- Purpose: IPv4 GRE demultiplexer that registers `IPPROTO_GRE`, dispatches packets to GRE version handlers, and provides shared GRE header parsing helpers.
- Important symbols: `gre_proto[]` is the RCU-protected handler table; `gre_add_protocol()` / `gre_del_protocol()` install per-version handlers with `cmpxchg`; `gre_parse_header()` extracts GRE flags/key/seq/protocol and handles WCCP and ERSPAN quirks; `gre_rcv()` and `gre_err()` are the IP protocol callbacks.
- Dependencies/config: relies on `struct gre_protocol` consumers elsewhere, `inet_add_protocol()`/`inet_del_protocol()`, RCU, and helper routines from `net/gre.h` and `net/erspan.h`.
- Integration role: central GRE ingress dispatch point for IPv4, letting GRE tunnel variants plug in by version without each owning IP protocol registration.
- Risks/study notes: `gre_parse_header()` is ABI-relevant because it defines what flag combinations are accepted and how keys are synthesized for ERSPAN; deletion waits on `synchronize_rcu()`, so handler replacement/removal semantics matter for module unload paths.

## `sources/bpf-next/net/ipv4/gre_offload.c`
- Purpose: GRE-specific GSO/GRO support for IPv4, with optional IPv6 registration of the same offload callbacks.
- Important symbols: `gre_gso_segment()` unwraps outer GRE, segments the inner payload, then rebuilds outer headers and checksum state; `gre_gro_receive()` aggregates GRE flows with limited supported flags; `gre_gro_complete()` finalizes GRO state and sets `SKB_GSO_GRE`.
- Dependencies/config: uses generic GRO/GSO infrastructure, `gro_find_receive_by_type()`, `skb_mac_gso_segment()`, and GRE header definitions; registered by `gre_offload_init()` with `inet_add_offload()` and optionally `inet6_add_offload()`.
- Integration role: performance path for GRE-encapsulated traffic, especially forwarding/tunneling cases that would otherwise pay per-packet costs.
- Risks/study notes: only version-0 GRE with `GRE_KEY`/`GRE_CSUM` is supported for GRO; sequence/routing flags force flush/reject; GRE checksum over FOU/GUE is explicitly unsupported in GRO because the GRE header position is not stable enough for checksum tracking; the segmentation path mutates `skb` header layout aggressively, so unwind behavior on error is important.

## `sources/bpf-next/net/ipv4/icmp.c`
- Purpose: ICMPv4 protocol implementation for transmit, receive, error delivery, echo handling, rate limiting, RFC 4884 extensions, and per-net initialization.
- Important symbols: `struct icmp_bxm` is the transmit assembly buffer; `icmp_err_convert[]` maps ICMP unreachable codes to socket errors; `icmp_global_allow()/icmp_global_consume()` implement global token-bucket limiting; `icmp_reply()` and `__icmp_send()` are the main send paths; `icmp_rcv()` dispatches inbound traffic through `icmp_pointers[]`; `icmp_build_probe()` implements extended echo/probe replies.
- Dependencies/config: depends on per-CPU raw ICMP sockets (`ipv4_icmp_sk`), routing/XFRM, raw/ping socket error delivery, optional NAT-aware `icmp_ndo_send()`, and many `net->ipv4` sysctls for echo policy, rate limiting, PMTU handling, and ICMP extensions.
- Integration role: shared ICMP service layer for the IPv4 stack, both generating control traffic and feeding transport protocols with asynchronous errors via `inet_protos[*].err_handler`.
- Risks/study notes: the send path mixes BH-disabled per-CPU locking, routing lookups, and ratelimiting, so lock/ordering assumptions matter; ICMP error suppression rules are strict and spread across multiple checks; extension-object support is opt-in and only for selected error types; `icmp_rcv()` has special handling for extended echo because it sits outside the `NR_ICMP_TYPES` table.

## `sources/bpf-next/net/ipv4/igmp.c`
- Purpose: IPv4 multicast membership and IGMP protocol implementation, including IGMPv1/v2/v3 queries/reports, socket/interface membership bookkeeping, source filtering, timers, procfs views, and device lifecycle hooks.
- Important symbols: `IGMP_V1_SEEN()` / `IGMP_V2_SEEN()` capture querier compatibility mode; timer/report machinery includes `igmp_start_timer()`, `igmp_send_report()`, `igmpv3_send_report()`, `igmp_heard_query()`, and `igmp_heard_report()`; membership APIs include `ip_mc_join_group()`, `ip_mc_leave_group()`, `ip_mc_source()`, `ip_mc_msfilter()`, `ip_mc_sf_allow()`; validation helpers `ip_mc_check_igmp*()` parse/verify IGMP packets.
- Dependencies/config: much of the behavior is gated by `CONFIG_IP_MULTICAST`; state lives across `struct in_device`, `struct ip_mc_list`, and `struct ip_sf_list`; concurrency mixes RTNL, RCU, per-group spinlocks, timers, netdevice notifications, and procfs iterators.
- Integration role: owns interface multicast filter programming, socket multicast membership state, outbound IGMP reports/leaves, and acceptance/filtering of multicast data based on per-socket/per-interface source filters.
- Risks/study notes: the most complex logic is IGMPv3 source-filter state transition handling (`sources`, `tomb`, `crcount`, include/exclude mode changes); there are parallel data structures for socket memberships and interface memberships; many code paths special-case `224.0.0.x` local multicast and querier version downgrade behavior; timer refcounting and deletion records are easy places to study for lifetime bugs.

## `sources/bpf-next/net/ipv4/igmp_internal.h`
- Purpose: tiny internal header for IGMP netlink notification support.
- Important symbols: `struct inet_fill_args` carries rtnetlink emission parameters; `inet_fill_ifmcaddr()` is declared for use by the implementation.
- Dependencies/config: depends on core skb/netdevice/ip_mc_list definitions supplied by includers.
- Integration role: shared declaration boundary for multicast-address rtnetlink message construction in `igmp.c`.
- Risks/study notes: small but ABI-adjacent inside the kernel because `inet_fill_ifmcaddr()` shapes multicast address notifications emitted to userspace.
