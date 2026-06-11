## `sources/bpf-next/net/netfilter/nf_flow_table_core.c`
- Purpose: core flowtable object lifecycle for netfilter flow offload: allocate from conntrack, attach routing metadata, hash/lookup two directional tuples, refresh/GC, NAT port fixups, and module/per-net setup.
- Important symbols: `flow_offload_alloc()`, `flow_offload_route_init()`, `flow_offload_add()`, `flow_offload_lookup()`, `flow_offload_teardown()`, `nf_flow_table_gc_run()`, `nf_flow_table_init()/free()`, `nf_flow_table_cleanup()`, `nf_flow_table_net_ops`, `nf_flow_table_module_init()`.
- Configuration/data model: one `flow_offload` stores original+reply `tuplehash[]`; `nf_flow_offload_rhash_params` hashes tuple bytes up to `__hash`; global `flowtables` list and `flowtable_lock` track all tables; `flow_offload_cachep` is the slab cache.
- Dependencies: conntrack state/timeouts, routing `dst_entry`, per-proto TCP/UDP timeout tables, `rhashtable`, delayed workqueue GC, optional HW offload hooks, procfs stats init, BPF registration.
- Integration role: this is the shared substrate used by family-specific hooks and hardware/XDP backends; it is the module that ties per-flow software forwarding, HW offload, teardown, and per-net accounting together.
- Risks: teardown/GC/HW-offload flag interactions are subtle; dual-hash insertion/removal must stay symmetric; `flow_offload_fixup_ct()` repairs conntrack after bypass and is easy to regress; route ownership differs by `xmit_type`, so `dst_release()` balance matters.
- Study notes: trace `flow_offload_alloc -> route_init -> add -> lookup/refresh -> teardown/free`; pay attention to timeout extension (`nf_flow_table_extend_ct_timeout`) and how NAT is represented only as flags plus tuple rewriting helpers.

## `sources/bpf-next/net/netfilter/nf_flow_table_inet.c`
- Purpose: registers the IPv4, IPv6, and mixed `NFPROTO_INET` flowtable types and provides the mixed-family ingress hook.
- Important symbols: `nf_flow_offload_inet_hook()`, `nf_flow_rule_route_inet()`, `flowtable_inet`, `flowtable_ipv4`, `flowtable_ipv6`, module init/exit.
- Dependencies: shared flowtable core/offload code plus family-specific handlers `nf_flow_offload_ip_hook()`, `nf_flow_offload_ipv6_hook()`, `nf_flow_rule_route_ipv4()`, `nf_flow_rule_route_ipv6()`.
- Integration role: nftables sees these `nf_flowtable_type` registrations; the mixed hook peeks through VLAN and PPPoE encapsulation to dispatch to the correct IP family fast path.
- Risks: only IPv4/IPv6 payloads are handled; unsupported encapsulated protocols fall back to `NF_ACCEPT`; route action returns `-1` for unknown `l3proto`, so callers must treat it as unsupported.
- Study notes: this file is thin glue; the real behavior lives in `nf_flow_table_core.c`, `nf_flow_table_ip.c`, and `nf_flow_table_offload.c`.

## `sources/bpf-next/net/netfilter/nf_flow_table_ip.c`
- Purpose: software datapath for flowtable forwarding for IPv4 and IPv6, including tuple extraction, encapsulation/tunnel parsing, NAT rewriting, TTL/hoplimit updates, and packet transmit.
- Important symbols: `nf_flow_state_check()`, `nf_flow_tuple_ip()/nf_flow_tuple_ipv6()`, `nf_flow_offload_ip_hook()`, `nf_flow_offload_ipv6_hook()`, `nf_flow_offload_forward()`, `nf_flow_offload_ipv6_forward()`, `nf_flow_encap_pop()/push()`, tunnel push helpers, `nf_flow_queue_xmit()`.
- Key structs/config: `nf_flowtable_ctx` tracks ingress device, parse offset, header size, and tunnel context; `nf_flow_xmit` carries resolved L2/L3 egress details; encapsulation supports VLAN, PPPoE, IPIP, and IPv6-in-IPv6.
- Dependencies: `sk_buff` parsing/mutation, checksum helpers, routing/neighbour lookup, GSO segmentation, tunnel helpers, flow lookup from core, conntrack accounting, IPv4/IPv6 header utilities.
- Integration role: this is the runtime fast path once a flow exists in the table; it rewrites packet headers based on stored tuples and emits the packet either directly, via neighbour resolution, or via XFRM.
- Risks: parse offsets and header writability checks are easy bug sources; tunnel/encap pop-push symmetry is subtle; MTU logic depends on stored tunnel counts; only limited protocols are eligible (`TCP`, `UDP`, optional `GRE`).
- Study notes: compare tuple extraction with route metadata stored by `nf_flow_table_core.c`; the hook flow is lookup -> forward validation -> decap/NAT -> decrement TTL/hoplimit -> resolve output -> enqueue.

## `sources/bpf-next/net/netfilter/nf_flow_table_offload.c`
- Purpose: translates `flow_offload` entries into TC flower/classifier offload rules, manages async add/delete/stats workqueues, and binds/unbinds devices for flowtable hardware offload.
- Important symbols: `nf_flow_rule_match()`, `nf_flow_rule_route_ipv4()/ipv6()`, `nf_flow_offload_add()/del()/stats()`, `flow_offload_work_handler()`, `nf_flow_table_offload_setup()`, `nf_flow_table_offload_init()/exit()`.
- Key configuration: `NF_FLOW_RULE_ACTION_MAX` bounds generated actions; three workqueues isolate add/delete/stats; `nf_flow_match` fills dissector key/mask state for flower offload; action builders emit mangle, checksum, tunnel, VLAN/PPPoE, and redirect steps.
- Dependencies: TC flow offload API, flow dissector keys, device lookup/refcounting, tunnel metadata (`lwtstate`), netfilter flowtable core, per-net flowtable stats.
- Integration role: this is the HW offload backend used when `nf_flowtable_hw_offload()` is enabled; core code schedules work here when flows are added, refreshed, or torn down.
- Risks: action budget exhaustion returns failures; device references in `FLOW_ACTION_REDIRECT` must be released in destroy path; match building assumes tuple/encap metadata is complete and consistent; bidirectional offload is flag-driven.
- Study notes: read `nf_flow_offload_rule_alloc()` together with `flowtable->type->action`; the separation is “build match”, then “build action list”, then “push rule through block callbacks”.

## `sources/bpf-next/net/netfilter/nf_flow_table_path.c`
- Purpose: computes forwarding path metadata for a conntrack-backed flow, including dst entries, ingress/egress interface mapping, VLAN/PPPoE/tunnel path details, and whether direct L2 forwarding is possible.
- Important symbols: `nft_xmit_type()`, `nft_default_forward_path()`, `nft_dev_fill_forward_path()`, `nft_dev_path_info()`, `nft_flow_tunnel_update_route()`, `nft_dev_forward_path()`, `nft_flow_route()`.
- Key struct: `nft_forward_info` accumulates derived egress info such as encapsulation stack, tunnel endpoints, L2 source/destination addresses, GSO requirement, and chosen `xmit_type`.
- Dependencies: nftables packet context, route lookup `nf_route()`, device path introspection (`dev_fill_forward_path()`), neighbour resolution, bridge/VLAN/PPPoE/tunnel device path types.
- Integration role: called during flow setup to populate `nf_flow_route`, which `nf_flow_table_core.c` then copies into persistent `flow_offload_tuple` route state.
- Risks: direct-forward eligibility depends on device/path type filtering; unsupported path types null out `indev`; tunnel route replacement releases prior `dst`; encapsulation depth is capped by `NF_FLOW_TABLE_ENCAP_MAX`.
- Study notes: this file explains where stored `encap`, `tun`, `h_source`, `h_dest`, `needs_gso_segment`, and `xmit_type` fields originate.

## `sources/bpf-next/net/netfilter/nf_flow_table_procfs.c`
- Purpose: exposes per-CPU flowtable workqueue counters under procfs.
- Important symbols: `nf_flow_table_cpu_seq_*`, `nf_flow_table_init_proc()`, `nf_flow_table_fini_proc()`.
- Dependencies: procfs `proc_create_net`, `seq_file`, per-cpu `net->ft.stat`.
- Integration role: debugging/observability companion to flow offload async work; paired with per-net alloc/free in `nf_flow_table_core.c`.
- Risks: stats are simple snapshots without aggregation; consumers must understand values are per-CPU and not synchronized totals.
- Study notes: exported format is just `wq_add`, `wq_del`, `wq_stats`.

## `sources/bpf-next/net/netfilter/nf_flow_table_xdp.c`
- Purpose: maintains an RCU-protected mapping from `net_device *` to `nf_flowtable *` for XDP-based flowtable attachment.
- Important symbols: `nf_flowtable_by_dev()`, `nf_flowtable_by_dev_insert()`, `nf_flowtable_by_dev_remove()`, `nf_flow_offload_xdp_setup()`.
- Key structs/config: hash table keyed by device pointer (`NF_XDP_HT_BITS=4`); each device can map to a list of flowtables, but lookup deliberately returns the first one.
- Dependencies: XDP offload setup path, RCU hash/list primitives, flowtable device bind/unbind commands.
- Integration role: non-HW-offload `nf_flow_table_offload_setup()` delegates here, so XDP mode uses this lightweight binding registry instead of TC callbacks.
- Risks: comment states users should bind a device to only one flowtable; multiple bindings silently prefer first element; delete path relies on `synchronize_rcu()` before freeing an emptied device bucket.
- Study notes: this file is registry glue, not the XDP datapath itself.

## `sources/bpf-next/net/netfilter/nf_hooks_lwtunnel.c`
- Purpose: manages a sysctl-controlled static branch enabling netfilter hooks for lwtunnel processing.
- Important symbols: `nf_hooks_lwtunnel_get()`, `nf_hooks_lwtunnel_set()`, `nf_hooks_lwtunnel_sysctl_handler()`, `netfilter_lwtunnel_init()/fini()`, `nf_lwtunnel_net_ops`.
- Configuration: sysctl `net/netfilter/nf_hooks_lwtunnel`; once enabled, disabling returns `-EBUSY`.
- Dependencies: `static_branch` infrastructure, per-net sysctl registration, `CONFIG_SYSCTL`.
- Integration role: per-net sysctl plumbing around a global feature flag used elsewhere in netfilter/lwtunnel code.
- Risks: enable is effectively one-way in this implementation; non-init netns allocate private table copies that must be freed on exit.
- Study notes: small control-plane file; behavior is mostly policy around the jump label.

## `sources/bpf-next/net/netfilter/nf_internals.h`
- Purpose: internal netfilter declarations and shared constants used across implementation files.
- Important symbols: `CTA_FILTER_F_*` filter-bit definitions, prototypes for `nf_queue_nf_hook_drop()`, `netfilter_log_init()`, conditional lwtunnel init/fini, raw hook entry insert/delete helpers.
- Dependencies: generic list/skbuff/netdevice headers; optional `CONFIG_LWTUNNEL`.
- Integration role: private cross-file interface layer inside `net/netfilter/`.
- Risks: consumers must treat this as internal ABI only; bit definitions are tied to conntrack netlink tuple filtering expectations.
- Study notes: useful as a map of cross-file coupling points in this subset.

## `sources/bpf-next/net/netfilter/nf_log.c`
- Purpose: central netfilter logger registry and per-net logger binding infrastructure, plus proc/sysctl exposure and emergency log buffer helpers.
- Important symbols: `nf_log_set()/unset()`, `nf_log_register()/unregister()`, `nf_log_bind_pf()/unbind_pf()`, `nf_logger_find_get()/put()`, `nf_log_packet()`, `nf_log_trace()`, `nf_log_buf_open()/add()/close()`, `netfilter_log_init()`.
- Key state/config: global `loggers[pf][type]`, per-net `net->nf.nf_loggers`, `nf_log_mutex`, sysctl `nf_log_all_netns`, proc entry `nf_log`, sysctl tree `net/netfilter/nf_log/*`.
- Dependencies: RCU, module refcounting, pernet ops, procfs/sysctl.
- Integration role: shared control plane used by concrete logger modules such as `nf_log_syslog.c`; packets call into this registry rather than a hard-coded backend.
- Risks: registry has both global logger registration and per-net default binding; callers must balance `nf_logger_find_get/put`; emergency buffer path disables bottom halves until returned.
- Study notes: distinguish three layers: global available loggers, per-net selected logger, and formatting/output performed elsewhere.

## `sources/bpf-next/net/netfilter/nf_log_syslog.c`
- Purpose: built-in syslog-format logger backend for ARP, IPv4, IPv6, bridge, and netdev traffic.
- Important symbols: `nf_log_allowed()`, `nf_log_dump_tcp_header()`, `dump_ipv4_packet()`, `dump_ipv6_packet()`, `nf_log_ip_packet()`, `nf_log_ip6_packet()`, `nf_log_netdev_packet()`, logger instances `nf_arp_logger`, `nf_ip_logger`, `nf_ip6_logger`, `nf_netdev_logger`, `nf_bridge_logger`.
- Configuration: honors `sysctl_nf_log_all_netns`; uses `NF_LOG_DEFAULT_MASK` and optional log flags to include MAC decode, UID/GID, TCP sequence/options, IP options.
- Dependencies: `nf_log.c` registry/buffer API, packet header parsers, bridge helpers, IPv4/IPv6 protocol helpers.
- Integration role: concrete module that registers loggers globally and binds them as per-net defaults during pernet init.
- Risks: packet dumping is complex and truncation-sensitive; recursion for embedded ICMP payloads is intentionally limited; logging can expose metadata like UID/GID when enabled.
- Study notes: follow the call chain `nf_log_packet()` in `nf_log.c` -> logger `logfn` here -> formatted `printk`.

## `sources/bpf-next/net/netfilter/nf_nat_amanda.c`
- Purpose: NAT helper for Amanda control traffic that rewrites advertised TCP ports carried inside UDP payloads.
- Important symbols: `nat_helper_amanda`, `help()`, module init/exit with `nf_nat_amanda_hook`.
- Dependencies: conntrack helper/expectation APIs, NAT helper APIs, UDP packet mangling via `nf_nat_mangle_udp_packet()`, Amanda conntrack hook definition.
- Integration role: protocol-specific helper that reserves/rewrites related-data ports so follow-on Amanda connections match the NATed control flow.
- Risks: drops if no port is available or payload mangling fails; assumes helper hook singleton via `BUG_ON(nf_nat_amanda_hook != NULL)`.
- Study notes: helper pattern is `save original port -> allocate replacement -> rewrite payload -> set expectation to follow master`.

## `sources/bpf-next/net/netfilter/nf_nat_bpf.c`
- Purpose: exposes unstable NAT setup functionality to XDP and TC BPF programs via BTF kfuncs.
- Important symbols: `bpf_ct_set_nat_info()`, `nf_bpf_nat_kfunc_set`, `register_nf_nat_bpf()`.
- API behavior: accepts only newly allocated `nf_conn___init` objects, validates IPv4/IPv6 family, constructs `nf_nat_range2`, optionally fixes port, and calls `nf_nat_setup_info()`.
- Dependencies: BPF kfunc registration, conntrack BPF allocation API, NAT core.
- Integration role: bridges BPF control-plane code to NAT conntrack initialization without requiring stable UAPI guarantees.
- Risks: interface is explicitly unstable; `NF_DROP` from NAT setup becomes `-ENOMEM`, which callers must interpret carefully.
- Study notes: this file is small but important for the repo’s BPF-facing NAT ABI surface.

## `sources/bpf-next/net/netfilter/nf_nat_core.c`
- Purpose: NAT core state management: tuple selection, collision handling, null bindings, hook dispatch integration, netlink NAT setup parsing, and module initialization.
- Important symbols: `nf_nat_setup_info()`, `nf_nat_alloc_null_binding()`, `nf_nat_packet()`, `nf_nat_inet_fn()`, `nf_nat_register_fn()/unregister_fn()`, `get_unique_tuple()`, `nf_nat_l4proto_unique_tuple()`, `find_best_ips_proto()`, `nfnetlink_parse_nat_setup()`, `nf_nat_init()/cleanup()`.
- Key state/config: `nf_nat_bysource` hash for source mapping reuse, `nf_nat_locks`, per-net `nat_net` hook-user tracking, `nat_hook` exported via RCU, NAT tuple collision heuristics and limited destructive retry for late TCP SYN collisions.
- Dependencies: conntrack core/helpers/seqadj/zones, siphash/jhash, netlink attribute parsing, BPF NAT registration, XFRM decode hooks, hook-entry raw insertion from `nf_internals.h`.
- Integration role: the central NAT engine used by protocol modules, nftables/xtables targets, helper modules, OVS/TC consumers, and BPF.
- Risks: tuple uniqueness logic is performance- and race-sensitive; source-hash cleanup must stay paired with conntrack lifecycle; hook registration multiplexes per-hook custom NAT logic through raw hook-entry lists; several paths rely on conntrack being unconfirmed.
- Study notes: study in layers: tuple selection, conntrack mutation, runtime packet manipulation decision, then hook registration/plumbing. The tuple collision comments are especially important for understanding odd edge cases.

## `sources/bpf-next/net/netfilter/nf_nat_ftp.c`
- Purpose: NAT helper for FTP control commands/responses carrying IP/port literals.
- Important symbols: `nat_helper_ftp`, `nf_nat_ftp_fmt_cmd()`, `nf_nat_ftp()`, module init/exit with `nf_nat_ftp_hook`, deprecated `ports` module parameter warning.
- Dependencies: conntrack FTP parser/types, NAT helper APIs, TCP payload mangling, expectation handling.
- Integration role: rewrites `PORT`, `PASV`, `EPRT`, and `EPSV` payloads so related FTP data channels follow NAT state.
- Risks: formatting differs by command and address family; helper drops when no expectation port can be allocated or payload rewrite fails; singleton hook assumption via `BUG_ON`.
- Study notes: compare with IRC/Amanda helpers; FTP adds protocol-aware string formatting rather than a plain numeric substitution.

## `sources/bpf-next/net/netfilter/nf_nat_helper.c`
- Purpose: shared NAT-helper utilities for in-payload address/port rewriting and expectation-following behavior.
- Important symbols: `__nf_nat_mangle_tcp_packet()`, `nf_nat_mangle_udp_packet()`, `nf_nat_follow_master()`, `nf_nat_exp_find_port()`, internal `mangle_contents()`, `enlarge_skb()`.
- Dependencies: skbuff linearization/expansion, checksum recalculation, conntrack seqadj, helper expectations, NAT core.
- Integration role: reusable substrate called by protocol-specific NAT helpers like FTP, IRC, and Amanda.
- Risks: packet length changes must update IP/IPv6 and TCP/UDP checksums correctly; TCP helper path optionally updates sequence adjustment state when payload length changes.
- Study notes: this file is the common “payload surgery” layer; protocol helpers mainly supply offsets, match lengths, and replacement strings.

## `sources/bpf-next/net/netfilter/nf_nat_irc.c`
- Purpose: NAT helper for IRC DCC payload rewriting.
- Important symbols: `nat_helper_irc`, `help()`, module init/exit with `nf_nat_irc_hook`, deprecated `ports` module parameter warning.
- Dependencies: conntrack IRC helper, TCP mangling helper, expectation APIs.
- Integration role: rewrites DCC-advertised IPv4 address and port so peer-to-peer side channels connect back through NAT correctly.
- Risks: payload format assumptions are protocol-specific and brittle; helper drops when port allocation or TCP rewrite fails; only numeric IPv4 DCC form is visible here.
- Study notes: implementation closely mirrors FTP helper structure but with IRC-specific `"<addr> <port>"` payload formatting.

## `sources/bpf-next/net/netfilter/nf_nat_masquerade.c`
- Purpose: implements masquerade NAT for IPv4/IPv6 and asynchronous conntrack cleanup when interface/address state changes.
- Important symbols: `nf_nat_masquerade_ipv4()`, `nf_nat_masquerade_ipv6()`, `nf_nat_masq_schedule()`, `device_cmp()`, `inet_cmp()`, notifier handlers, `nf_nat_masquerade_inet_register_notifiers()/unregister_notifiers()`.
- Key config/state: `masq_refcnt`, `masq_worker_count`, `MAX_MASQ_WORKER_COUNT=16`, work items that iterate conntrack and kill affected entries.
- Dependencies: address selection (`inet_select_addr`, `ipv6_dev_get_saddr`), conntrack iteration cleanup, netdevice/inetaddr/inet6addr notifiers, NAT core.
- Integration role: specialized NAT mode that binds source NAT to current egress interface addresses and cleans stale mappings when those addresses disappear.
- Risks: cleanup is best-effort and can be skipped when worker pressure/allocation fails; notifier refcounting must stay balanced; IPv6 notifier path runs from atomic context and therefore defers work.
- Study notes: distinguish data-plane address selection from control-plane cleanup scheduling.

## `sources/bpf-next/net/netfilter/nf_nat_ovs.c`
- Purpose: NAT execution helper for Open vSwitch and TC conntrack actions.
- Important symbols: `nf_ct_nat_execute()`, `nf_ct_nat()`.
- Behavior: handles established/related/new ct states, initializes NAT state from action-provided range or null binding, applies reverse NAT for reply direction, and can run both source and destination NAT on a packet.
- Dependencies: NAT core, ICMP/ICMPv6 reply translation, conntrack action flags.
- Integration role: exposes NAT semantics to OVS/TC without going through the ordinary netfilter hook pipeline.
- Risks: hook numbers are synthesized (`LOCAL_IN` for source NAT, `LOCAL_OUT` for destination NAT) to reuse core logic; caller-provided `action` bitmask is both input and output and must be managed carefully.
- Study notes: useful reference for “NAT outside classic hooks” behavior.

## `sources/bpf-next/net/netfilter/nf_nat_proto.c`
- Purpose: packet-level NAT manipulation routines for L4 protocols plus IPv4/IPv6 NAT hook wrappers and registration helpers.
- Important symbols: `nf_nat_manip_pkt()`, `nf_nat_csum_recalc()`, `nf_nat_icmp_reply_translation()`, `nf_nat_icmpv6_reply_translation()`, `nf_nat_ipv4_register_fn()/unregister_fn()`, `nf_nat_ipv6_register_fn()/unregister_fn()`, `nf_nat_inet_register_fn()/unregister_fn()`.
- Protocol support: TCP, UDP, SCTP, ICMP, ICMPv6, GRE; includes checksum update helpers for IPv4/IPv6 and routing/XFRM fixups when NAT changes addresses or ports.
- Dependencies: NAT core, conntrack, routing, XFRM, IPv6 extension-header parsing, netfilter hook API.
- Integration role: this is the per-packet mutation engine and canonical IPv4/IPv6 hook plumbing used by higher-level NAT modules.
- Risks: checksum/update logic is protocol- and family-specific; local input/output paths must repair stale early-demux sockets or routes after NAT; ICMP error translation mutates inner and outer packets.
- Study notes: separate “tuple chosen” from “packet rewritten”; the latter lives here.

## `sources/bpf-next/net/netfilter/nf_nat_redirect.c`
- Purpose: implements NAT REDIRECT for IPv4 and IPv6 by choosing a local destination address and delegating to NAT core as destination NAT.
- Important symbols: `nf_nat_redirect()`, `nf_nat_redirect_ipv4()`, `nf_nat_redirect_ipv6()`, `nf_nat_redirect_ipv6_usable()`.
- Behavior: local-out redirects to loopback; prerouting redirects to an address on the ingress device, with IPv6 filtering out mapped/tentative/unscoped-unsuitable addresses.
- Dependencies: conntrack NAT setup, device address enumeration for IPv4/IPv6.
- Integration role: specialized target helper built on top of `nf_nat_setup_info()`.
- Risks: prerouting drops if no usable local address exists; IPv6 address selection depends on scope and tentative-state checks.
- Study notes: small wrapper file; most semantics come from NAT core, while this file’s main job is picking `newdst`.
