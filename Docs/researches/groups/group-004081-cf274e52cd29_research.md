## `sources/bpf-next/net/ipv6/netfilter/ip6table_mangle.c`
- Purpose: legacy `ip6tables` IPv6 `mangle` table module. It installs a table named `"mangle"` on the standard IPv6 netfilter hooks and dispatches rule evaluation through `ip6t_do_table()`.
- Important symbols/config: `MANGLE_VALID_HOOKS` covers `PRE_ROUTING`, `LOCAL_IN`, `FORWARD`, `LOCAL_OUT`, `POST_ROUTING`. `packet_mangler` sets `.af = NFPROTO_IPV6` and `.priority = NF_IP6_PRI_MANGLE`.
- Integration role: `ip6table_mangle_hook()` special-cases `NF_INET_LOCAL_OUT` via `ip6t_mangle_out()`. That path snapshots IPv6 src/dst, mark, hop limit, and first 32 bits of the header (version/traffic class/flow label) before rule evaluation, then forces `ip6_route_me_harder()` if those routing-relevant fields changed.
- Dependencies: xtables/netfilter registration helpers (`xt_register_template`, `xt_hook_ops_alloc`, `ip6t_register_table`), IPv6 header accessors, per-net namespace teardown via `pernet_operations`.
- Risks/study notes: the flowlabel snapshot is done via raw cast to `u_int32_t *`; it is intentionally coarse and includes version bits. The module has the usual three-part lifecycle: template registration, hook-op allocation, per-net table registration.

## `sources/bpf-next/net/ipv6/netfilter/ip6table_nat.c`
- Purpose: legacy IPv6 `nat` table support for `ip6tables`. It provides the `"nat"` xtable and wires it into NAT-specific hook registration.
- Important symbols/config: `nf_nat_ipv6_table.valid_hooks` includes `PRE_ROUTING`, `POST_ROUTING`, `LOCAL_OUT`, `LOCAL_IN`. `nf_nat_ipv6_ops[]` binds `ip6t_do_table` at `NF_IP6_PRI_NAT_DST` or `NF_IP6_PRI_NAT_SRC` depending on hook.
- Integration role: table creation (`ip6table_nat_table_init`) is separate from lookup-hook registration (`ip6t_nat_register_lookups`). Per-net private state `struct ip6table_nat_pernet` stores the duplicated `nf_hook_ops` array actually registered with `nf_nat_ipv6_register_fn()`.
- Dependencies: xtables table lookup (`xt_find_table`), NAT registration helpers, per-net generic storage (`net_generic` with `ip6table_nat_net_id`).
- Risks/study notes: init order matters and is documented in code: per-net storage must exist before calling `ip6t_nat_register_lookups()`. Cleanup is split between `.pre_exit` unregistering NAT hooks and `.exit` removing the table, which avoids teardown ordering bugs.

## `sources/bpf-next/net/ipv6/netfilter/ip6table_raw.c`
- Purpose: legacy IPv6 `raw` table for `ip6tables`, used early in the packet path.
- Important symbols/config: `RAW_VALID_HOOKS` is only `PRE_ROUTING | LOCAL_OUT`. The module parameter `raw_before_defrag` switches the table priority between `NF_IP6_PRI_RAW` and `NF_IP6_PRI_RAW_BEFORE_DEFRAG`.
- Integration role: `ip6table_raw_table_init()` picks one of two `xt_table` descriptors based on the module parameter, then registers it with preallocated hook ops from `xt_hook_ops_alloc(table, ip6t_do_table)`.
- Dependencies: xtables registration, net namespace lifecycle hooks, module param infrastructure.
- Risks/study notes: `ip6table_raw_fini()` always unregisters `&packet_raw`, even if init used `packet_raw_before_defrag`; that may be correct if unregister is keyed by name/family, but it is the subtle point to verify when studying teardown behavior. The feature flag materially changes interaction with IPv6 defragmentation.

## `sources/bpf-next/net/ipv6/netfilter/ip6table_security.c`
- Purpose: legacy IPv6 `security` table used by MAC/LSM-style policy separation from DAC-oriented filtering.
- Important symbols/config: `SECURITY_VALID_HOOKS` includes `LOCAL_IN`, `FORWARD`, `LOCAL_OUT`; `security_table.priority = NF_IP6_PRI_SECURITY`.
- Integration role: straightforward xtables table module: register template, allocate hook ops using `ip6t_do_table`, then enable per-net instances with `ip6t_register_table`.
- Dependencies: `ip6_tables.h`, slab/freeing of initial replacement table, per-net exit callbacks.
- Risks/study notes: this file is intentionally minimal compared with `mangle`/`nat`; no packet mutation or reroute logic is here, only table plumbing.

## `sources/bpf-next/net/ipv6/netfilter/nf_conntrack_reasm.c`
- Purpose: IPv6 fragment reassembly implementation used specifically by connection tracking / netfilter defragmentation, not generic local-delivery reassembly.
- Important symbols/config: global `inet_frags nf_frags`; per-net state `struct nft_ct_frag6_pernet`; exported entry point `nf_ct_frag6_gather()`. Sysctls expose timeout and high/low thresholds under `net/netfilter`.
- Integration role: `nf_ct_frag6_gather()` finds the fragment header, rejects truncated first fragments, locates/creates a queue with `fq_find()`, and feeds fragments into `nf_ct_frag6_queue()`. When complete, `nf_ct_frag6_reasm()` removes the fragment header, rebuilds payload metadata, updates ECN, and marks the skb fragmented in `IP6CB`.
- Dependencies: shared IPv6 fragment infrastructure (`inet_frags`, `frag_queue`, `ip6frag_*` helpers), net namespace registration, sysctl registration, skb checksum helpers.
- Risks/study notes: several failure modes intentionally map to drop or “queued” semantics (`-EINPROGRESS`, `-EPROTO`, `-EINVAL`). `find_prev_fhdr()` walks extension headers manually; malformed or truncated chains are a key study area. Reassembly mutates skb layout via `memmove`, so header offsets and checksum adjustments are critical correctness points.

## `sources/bpf-next/net/ipv6/netfilter/nf_defrag_ipv6_hooks.c`
- Purpose: netfilter-facing IPv6 defragmentation hook module. It turns the conntrack reassembly engine into actual netfilter hooks on `PRE_ROUTING` and `LOCAL_OUT`.
- Important symbols/config: `ipv6_defrag_ops[]` registers `ipv6_defrag()` at `NF_IP6_PRI_CONNTRACK_DEFRAG`. `defrag6_mutex` serializes per-net enable/disable reference counting in `net->nf.defrag_ipv6_users`.
- Integration role: `ipv6_defrag()` skips packets already associated with real conntrack entries or marked `IP_CT_UNTRACKED`, then calls `nf_ct_frag6_gather()`. `-EINPROGRESS` becomes `NF_STOLEN`; success is `NF_ACCEPT`; errors are dropped.
- Dependencies: conntrack presence checks, bridge netfilter routing (`nf_bridge_in_prerouting`), exported enable/disable hook pointer `nf_defrag_v6_hook`.
- Risks/study notes: defrag users are refcounted per netns, with overflow protection. The defrag “user” passed to reassembly includes zone-based offsets, so conntrack zone handling is part of queue separation.

## `sources/bpf-next/net/ipv6/netfilter/nf_dup_ipv6.c`
- Purpose: core IPv6 packet duplication helper, extracted from older `xt_TEE` logic.
- Important symbols/config: `nf_dup_ipv6_route()` builds a `flowi6` toward a configured gateway and optional output interface, then replaces `skb_dst`. Exported API is `nf_dup_ipv6()`.
- Integration role: `nf_dup_ipv6()` clones the skb with `pskb_copy()`, clears conntrack state to `IP_CT_UNTRACKED` when enabled, decrements hop limit for inbound hooks, reroutes the clone, and sends it via `ip6_local_out()`.
- Dependencies: IPv6 routing (`ip6_route_output`), destination cache helpers, conntrack reset APIs, `current->in_nf_duplicate` recursion guard.
- Risks/study notes: the recursion guard prevents duplicate-trigger loops. Hop limit is decremented only for `PRE_ROUTING`/`LOCAL_IN`, matching the fact the duplicate is reinjected as locally originated output.

## `sources/bpf-next/net/ipv6/netfilter/nf_reject_ipv6.c`
- Purpose: shared IPv6 reject/reset engine used by netfilter targets and nftables expressions.
- Important symbols/config: builders `nf_reject_skb_v6_tcp_reset()` and `nf_reject_skb_v6_unreach()` allocate reply skbs; send-side helpers are `nf_send_reset6()` and `nf_send_unreach6()`.
- Integration role: validates incoming IPv6/TCP/ICMPv6 structure, verifies checksums, constructs reply IPv6 and TCP/ICMPv6 headers, resolves routing, attaches conntrack state for TCP resets, and emits via `ip6_local_out()` or direct bridged transmit.
- Dependencies: IPv6 extension-header walking (`ipv6_skip_exthdr`), routing/XFRM lookup, bridge netfilter helpers, checksum helpers.
- Risks/study notes: many early exits are protocol-safety checks: no RST to RST, no ICMPv6 unreachable in response to ICMPv6 unreachable, and only unicast addresses for TCP reset generation. Bridged traffic has a separate transmit path to preserve expected Ethernet source MAC behavior.

## `sources/bpf-next/net/ipv6/netfilter/nf_socket_ipv6.c`
- Purpose: IPv6 socket lookup support for netfilter socket matching / transparent proxy related logic.
- Important symbols/config: `nf_sk_lookup_slow_v6()` is the exported slow-path lookup. It handles direct TCP/UDP packets and ICMPv6 errors quoting inner transport headers.
- Integration role: parses the packet transport header, extracts 4-tuple or quoted inner 4-tuple, optionally rewrites destination lookup keys using conntrack original-direction tuple when handling NATed replies, then queries `inet6_lookup()` or `udp6_lib_lookup()`.
- Dependencies: IPv6 header walkers (`ipv6_find_hdr`, `ipv6_skip_exthdr`), conntrack tuple/state access, TCP/UDP socket lookup tables.
- Risks/study notes: fragment-containing packets are rejected (`fragoff` nonzero). ICMPv6 handling is partial by design: only error messages with quoted TCP/UDP packets are used for socket lookup.

## `sources/bpf-next/net/ipv6/netfilter/nf_tproxy_ipv6.c`
- Purpose: IPv6 transparent proxy helper routines for selecting local addresses and sockets.
- Important symbols/config: `nf_tproxy_laddr6()` chooses a usable local IPv6 address from the ingress device if the user did not supply one. `nf_tproxy_get_sock_v6()` performs listener or established-socket lookup. `nf_tproxy_handle_time_wait6()` upgrades SYNs hitting TIME_WAIT sockets to listeners when possible.
- Integration role: TCP lookups use `inet6_lookup_listener()` or `__inet6_lookup_established()`. UDP lookups use `udp6_lib_lookup()` and then filter by connected/wildcard semantics according to `lookup_type`.
- Dependencies: inet6 hashtables, per-interface IPv6 address lists, TPROXY lookup type enum and TIME_WAIT helpers.
- Risks/study notes: listener lookups intentionally allow wildcard-bound sockets here; comments note later filtering elsewhere for some users. TIME_WAIT handling is TCP-only and only on pure SYN packets.

## `sources/bpf-next/net/ipv6/netfilter/nft_dup_ipv6.c`
- Purpose: nftables IPv6 `dup` expression wrapper around `nf_dup_ipv6()`.
- Important symbols/config: private data `struct nft_dup_ipv6 { u8 sreg_addr; u8 sreg_dev; }`; netlink attributes `NFTA_DUP_SREG_ADDR` and optional `NFTA_DUP_SREG_DEV`.
- Integration role: `nft_dup_ipv6_eval()` reads an IPv6 gateway address and optional output interface index from nft registers and calls the shared duplication core.
- Dependencies: nft register parsing/dumping, nft expression registration, shared IPv6 dup helper.
- Risks/study notes: policy marks both attrs as `NLA_U32`, but `sreg_addr` is parsed as a register containing `sizeof(struct in6_addr)` bytes; the attribute encodes a register selector, not raw address payload.

## `sources/bpf-next/net/ipv6/netfilter/nft_fib_ipv6.c`
- Purpose: nftables IPv6 FIB expression implementation for address-type and output-interface style route lookups.
- Important symbols/config: shared private state is `struct nft_fib`. `nft_fib6_flowi_init()` populates `flowi6` from packet direction and flags like `NFTA_FIB_F_DADDR`, `NFTA_FIB_F_IIF`, `NFTA_FIB_F_OIF`, `NFTA_FIB_F_MARK`.
- Integration role: `nft_fib6_eval_type()` returns a route/address classification such as `RTN_LOCAL`, `RTN_UNICAST`, `RTN_MULTICAST`, `RTN_PROHIBIT`. `nft_fib6_eval()` instead stores an interface result when the resolved next hop matches the requested device context.
- Dependencies: IPv6 fib lookup (`fib6_lookup`), nft core helpers, l3 master device helpers, IPv6 address typing.
- Risks/study notes: there are explicit skips for packets where result is already obvious (`nft_fib_can_skip`) and for a specific ICMPv6 case with unspecified source plus link-local destination. Anycast/local/reject routes are treated specially and may suppress interface result storage.

## `sources/bpf-next/net/ipv6/netfilter/nft_reject_ipv6.c`
- Purpose: nftables IPv6 `reject` expression, delegating actual packet generation to the shared reject core.
- Important symbols/config: `nft_reject_ipv6_eval()` switches on `struct nft_reject.type`, supporting `NFT_REJECT_ICMP_UNREACH` and `NFT_REJECT_TCP_RST`.
- Integration role: emits the reply via `nf_send_unreach6()` or `nf_send_reset6()`, then unconditionally sets verdict to `NF_DROP`.
- Dependencies: nft generic reject init/dump/validate helpers and IPv6 reject helpers.
- Risks/study notes: almost all policy and encoding validation lives in shared nft reject helpers; this file is just the IPv6 family binding.

## `sources/bpf-next/net/ipv6/output_core.c`
- Purpose: small core IPv6 output helpers used even when full IPv6 support is modular/static, especially around GSO/GRO and packet output.
- Important symbols/config: `ipv6_proxy_select_ident()` and `ipv6_select_ident()` generate fragment identifiers via `__ipv6_select_ident()`, which currently returns `get_random_u32_above(0)`. `ip6_find_1stfragopt()` locates the first fragmentable extension-header position.
- Integration role: `__ip6_local_out()` finalizes payload length, initializes `IP6CB(skb)->nhoff`, passes through `l3mdev_ip6_out()`, then runs the `NF_INET_LOCAL_OUT` hook chain. `ip6_local_out()` follows with `dst_output()` if the hook path returns `1`.
- Dependencies: IPv6 header helpers, netfilter hook API, l3 master device handoff.
- Risks/study notes: `ip6_find_1stfragopt()` has nuanced extension-header ordering logic, especially around routing headers and destination options. `ipv6_proxy_select_ident()` exists specifically for broken UFO clients that omit a fragment ID.

## `sources/bpf-next/net/ipv6/ping.c`
- Purpose: IPv6 ping socket implementation (`SOCK_DGRAM`, `IPPROTO_ICMPV6`) plus procfs exposure.
- Important symbols/config: `ping_v6_sendmsg()` is the main transmit path; `pingv6_prot` defines the protocol operations; `pingv6_protosw` registers it with the inet6 stack.
- Integration role: validates/preprocesses destination and scope rules, parses ancillary IPv6 tx control data, does route lookup with `ip6_sk_dst_lookup_flow()`, builds a fake ICMPv6 header context (`pingfakehdr`), and sends through `ip6_append_data()` followed by `icmpv6_push_pending_frames()`.
- Dependencies: generic ping helpers, IPv6 datagram routing/options helpers, BPF cgroup connect hook in `ping_v6_pre_connect()`, optional procfs per-net registration.
- Risks/study notes: control-message parsing is explicitly incomplete for changing txoptions/flow info; parsed options are dropped after validation. The module installs real IPv6 callback pointers into `pingv6_ops` at init and swaps them back to dummy stubs on exit.

## `sources/bpf-next/net/ipv6/proc.c`
- Purpose: procfs reporting for IPv6 socket usage and SNMP/MIB counters.
- Important symbols/config: creates per-net `/proc/net/sockstat6`, `/proc/net/snmp6`, and `/proc/net/dev_snmp6/*`. Static MIB descriptor tables map names to counter indexes.
- Integration role: `sockstat6_seq_show()` reports in-use TCP6/UDP6/RAW6 sockets and fragment queue counts/memory. `snmp6_seq_show()` and `snmp6_dev_seq_show()` emit global and per-interface IPv6/ICMPv6/UDPv6 statistics by aggregating percpu counters or reading atomic arrays.
- Dependencies: procfs seq APIs, SNMP batching helpers, per-net registration, `inet6_dev` stats structures.
- Risks/study notes: `snmp6_seq_show_icmpv6msg()` prints both compatibility names and numeric `TypeN` entries, so some counters intentionally appear in two naming schemes. Device registration requires `proc_net_devsnmp6` to exist first.

## `sources/bpf-next/net/ipv6/protocol.c`
- Purpose: global registration tables for IPv6 next-header protocol handlers and offload handlers.
- Important symbols/config: `inet6_protos[]` exists only when `CONFIG_IPV6` is enabled; `inet6_offloads[]` always exists here. Registration/removal uses `cmpxchg()` on array slots indexed by protocol number.
- Integration role: `inet6_add_protocol()` / `inet6_del_protocol()` manage dispatch handlers such as the fragment reassembly protocol. `inet6_add_offload()` / `inet6_del_offload()` do the same for GRO/GSO/offload handlers.
- Dependencies: RCU-visible arrays plus `synchronize_net()` on deletion to flush concurrent readers.
- Risks/study notes: only one handler per protocol slot is supported; add returns `-1` on collision rather than chaining. Deletion is exact-pointer based.

## `sources/bpf-next/net/ipv6/raw.c`
- Purpose: full IPv6 raw socket implementation, including demux, send/receive paths, socket options, procfs, and protocol registration.
- Important symbols/config: exported hash table `raw_v6_hashinfo`; matching helper `raw_v6_match()`; receive path `rawv6_rcv()`; send path `rawv6_sendmsg()`. `rawv6_prot` and `inet6_sockraw_ops` define the socket behavior.
- Integration role: inbound packets are demultiplexed by `ipv6_raw_deliver()`/`raw6_local_deliver()`, cloned per matching socket, optionally filtered for ICMPv6/MH, and queued after checksum/XFRM handling. Outbound sends support both header-included (`IPV6_HDRINCL`) and kernel-built IPv6 headers, with flowlabel/options parsing and route lookup.
- Dependencies: large slice of IPv6 core: routing, extension-header handling, xfrm, multicast routing ioctls, procfs, raw socket generic helpers, optional MIPv6 filter callback.
- Risks/study notes: checksum handling is subtle and split across receive and corked send paths (`rawv6_push_pending_frames()`). Binding rules enforce IPv6-only semantics and scope-id requirements for scoped addresses. This file is a major integration point between socket API behavior and IPv6 packet construction.

## `sources/bpf-next/net/ipv6/reassembly.c`
- Purpose: generic IPv6 fragment reassembly for local delivery, distinct from the conntrack-specific reassembler.
- Important symbols/config: global `inet_frags ip6_frags`; protocol handler `frag_protocol` registered on `IPPROTO_FRAGMENT`; per-net sysctls under `net/ipv6` for fragment thresholds and timeout.
- Integration role: `ipv6_frag_rcv()` is the next-header handler. It validates fragment headers, rejects truncated first fragments per RFC 8200, queues fragments via `ip6_frag_queue()`, and on completion calls `ip6_frag_reasm()` to remove the fragment header, rebuild skb layout, update ECN, stats, and `IP6CB` metadata.
- Dependencies: IPv6 protocol registration (`inet6_add_protocol`), shared fragment queue infrastructure, ICMPv6 parameter-problem generation, per-net fqdir setup.
- Risks/study notes: unlike the conntrack reassembler, this path maintains IPv6 SNMP stats aggressively on each success/failure mode, including overlap failures. `prob_offset` drives RFC-compliant ICMPv6 error reporting for malformed fragment offsets. The separation between generic local-delivery reassembly and netfilter defrag is a key architectural distinction.
