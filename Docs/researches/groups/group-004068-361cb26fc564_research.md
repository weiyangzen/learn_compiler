## `sources/bpf-next/net/ipv4/netfilter/nf_nat_pptp.c`
- Purpose: IPv4 Netfilter NAT helper glue for PPTP control/GRE flows. It rewrites PPTP call IDs in TCP control packets and aligns GRE expectations/NAT state so the data tunnel follows the translated control session.
- Important symbols: `pptp_nat_expected()` applies NAT setup to expected GRE related connections; `pptp_outbound_pkt()` rewrites outbound PNS-originated call IDs, notably deriving a translated call ID from the TCP reply tuple port; `pptp_exp_gre()` rewrites GRE expectation tuples/saved keys; `pptp_inbound_pkt()` rewrites peer call IDs on PAC->PNS control packets; `pptp_hooks` exports the helper vtable through `nf_nat_pptp_hook`.
- Dependencies/configuration: relies on conntrack/NAT helper infrastructure (`nf_nat_setup_info`, `nf_nat_mangle_tcp_packet`, expectation APIs, GRE/PPTP conntrack structs from `nf_conntrack_pptp.h` and `nf_conntrack_proto_gre.h`). Module lifecycle is just hook publication via RCU in `nf_nat_helper_pptp_init/fini`.
- Integration role: sits behind the PPTP conntrack helper and is called for control-plane parsing and GRE expectation creation; the NAT core and conntrack helper share state through `nf_conn_nat`, `nf_ct_pptp_master`, and `nf_nat_pptp`.
- Risks: explicitly documented limitation that multiple calls inside one control session break because translated call ID is borrowed from TCP source port; uses `BUG_ON(ct->status & IPS_NAT_DONE_MASK)` in expectation path; packet mangling failure drops traffic.
- Study notes: follow the two IDs carefully: original/master `pns_call_id` and `pac_call_id` versus translated values stored in `nat_pptp_info`. The direction handling in tuple construction is the key to understanding why both expected GRE directions are rewritten.

## `sources/bpf-next/net/ipv4/netfilter/nf_nat_snmp_basic_main.c`
- Purpose: basic SNMP ALG for NATed IPv4 networks. It scans ASN.1/BER SNMP payloads and rewrites embedded IPv4 addresses so application-level addresses match static NAT.
- Important symbols: `struct snmp_ctx` carries translation state and UDP checksum pointer; `fast_csum()` incrementally repairs UDP checksum when a 4-byte address is changed; `snmp_version()` accepts only SNMPv1/v2; `snmp_helper()` rewrites a BER-decoded IPv4 field from `ctx.from` to `ctx.to`; `snmp_translate()` runs the ASN.1 decoder; `help()` is the conntrack helper entry.
- Dependencies/configuration: depends on generated ASN.1 decoder definitions from `"nf_nat_snmp_basic.asn1.h"`, conntrack helper registration, UDP/IP header access, and NAT hook export via `nf_nat_snmp_hook`. `snmp_trap_helper` binds to UDP dst `162` (`snmp_trap` helper).
- Integration role: invoked for SNMP replies and originating traps on NATed flows; it does not create expectations, only payload rewriting guarded by UDP length validation and `skb_ensure_writable`.
- Risks: only SNMPv1/v2 supported; parser failure drops the packet; global `snmp_lock` serializes translation work; checksum adjustment is tightly coupled to 4-byte aligned/unaligned address replacement logic.
- Study notes: the actual BER traversal is external; this file’s logic is mostly policy around when to translate and how to update checksum cheaply after in-place address replacement.

## `sources/bpf-next/net/ipv4/netfilter/nf_reject_ipv4.c`
- Purpose: shared IPv4 reject implementation for Netfilter, generating TCP RSTs or ICMP unreachable replies from an offending packet.
- Important symbols: `nf_reject_iphdr_validate()` sanity-checks IPv4 headers; `nf_reject_skb_v4_tcp_reset()` and `nf_reject_skb_v4_unreach()` build standalone reply skbs; `nf_send_reset()` and `nf_send_unreach()` actively emit those responses; `nf_reject_ip_tcphdr_get()` rejects fragments, non-TCP, inbound RSTs, and bad checksums; `nf_reject_iphdr_put()` and `nf_reject_ip_tcphdr_put()` synthesize reply headers.
- Dependencies/configuration: uses routing (`nf_ip_route`, `ip_route_me_harder`), checksum helpers, conntrack attachment/closing state, bridge-netfilter special casing, and exported helpers in `<net/netfilter/ipv4/nf_reject.h>`.
- Integration role: reusable core for iptables/nftables reject actions. `nft_reject_ipv4.c` is a thin expression wrapper around these exports.
- Risks: rejects fragments conservatively; ICMP generation avoids ICMP-unreach-to-ICMP-unreach loops; bridge path rewrites L2 headers manually and depends on original bridge metadata; checksum validation failures suppress responses.
- Study notes: distinguish “build an skb” helpers from “send now” helpers. The bridged traffic branch in `nf_send_reset()` is easy to miss but important for correct source MAC behavior.

## `sources/bpf-next/net/ipv4/netfilter/nf_socket_ipv4.c`
- Purpose: slow-path IPv4 socket lookup infrastructure for Netfilter matches/targets that need to map packets back to local sockets.
- Important symbols: `extract_icmp4_fields()` parses quoted inner TCP/UDP 4-tuples from ICMP errors; `nf_socket_get_sock_v4()` dispatches to `inet_lookup` or `udp4_lib_lookup`; `nf_sk_lookup_slow_v4()` handles TCP/UDP directly or ICMP-related packets and optionally rewrites lookup destination using conntrack original tuple for SNAT reply traffic.
- Dependencies/configuration: depends on core TCP/UDP lookup APIs and, conditionally, conntrack (`CONFIG_NF_CONNTRACK`) to recover original addresses for reply-direction NATed flows.
- Integration role: supports socket-aware Netfilter features such as transparent proxying / socket matches by providing a protocol-aware local socket resolution path.
- Risks: ignores fragmented IPv4 packets; only TCP/UDP and ICMP quoting TCP/UDP are supported; conntrack rewrite only handles specific reply states (`ESTABLISHED_REPLY`, `RELATED_REPLY`) with `IPS_SRC_NAT_DONE`.
- Study notes: the ICMP path resolves the inner packet tuple, not the outer ICMP tuple. The NAT-aware address rewrite is the non-obvious part that makes socket lookup work on SNAT replies.

## `sources/bpf-next/net/ipv4/netfilter/nf_tproxy_ipv4.c`
- Purpose: IPv4 transparent proxy support helpers for looking up candidate sockets and handling TIME_WAIT corner cases.
- Important symbols: `nf_tproxy_handle_time_wait4()` converts a TCP TIME_WAIT match into a listener lookup when a bare SYN arrives; `nf_tproxy_laddr4()` chooses the local redirect address, preferring a user-specified address then the first non-secondary interface address; `nf_tproxy_get_sock_v4()` performs TCP/UDP listener or established lookups according to `enum nf_tproxy_lookup_t`.
- Dependencies/configuration: uses TCP established/listener lookup APIs, UDP socket lookup, inet device address iteration, and exported tproxy interfaces from `<net/netfilter/nf_tproxy.h>`.
- Integration role: shared helper layer for TPROXY rules and socket redirection logic in Netfilter.
- Risks: UDP “listener vs established” inference is based on `sk_state == TCP_ESTABLISHED` and wildcard bind checks, which is subtle; `nf_tproxy_laddr4()` picks the first primary address on the ingress device, which may be surprising on multi-address interfaces.
- Study notes: for TCP, lookup type matters a lot; for UDP, the same lookup returns a socket that is filtered post hoc into “connected” versus “listener” semantics.

## `sources/bpf-next/net/ipv4/netfilter/nft_dup_ipv4.c`
- Purpose: nftables IPv4 `dup` expression implementation that duplicates a packet toward a gateway and optional egress device.
- Important symbols: `struct nft_dup_ipv4` stores source register indices for gateway address and device; `nft_dup_ipv4_eval()` reads those registers and calls `nf_dup_ipv4()`; `nft_dup_ipv4_init()` validates and binds registers from netlink attrs; `nft_dup_ipv4_dump()` serializes the expression state back to netlink.
- Dependencies/configuration: uses nftables expression registration, netlink attr policy (`NFTA_DUP_SREG_ADDR`, `NFTA_DUP_SREG_DEV`), and the IPv4 duplication helper from `nf_dup_ipv4.h`.
- Integration role: small expression module registered as `dup` for `NFPROTO_IPV4`.
- Risks: expression assumes register contents contain a valid `struct in_addr` and optional integer device index; no runtime validation beyond parser-time register sizing.
- Study notes: this is mostly nftables boilerplate. The data path is a single `nf_dup_ipv4()` call; the important part is how register-based parameters are wired.

## `sources/bpf-next/net/ipv4/netfilter/nft_fib_ipv4.c`
- Purpose: nftables IPv4 `fib` expression backend for route/interface/address-type queries.
- Important symbols: `get_saddr()` suppresses unusable multicast/broadcast/zeronet source values; `nft_fib4_eval_type()` computes address type via `inet_dev_addr_type`/`inet_addr_type_dev_table`; `nft_fib4_eval()` performs `fib_lookup()` and stores OIF/OIFNAME-style results through `nft_fib_store_result`; `nft_fib4_select_ops()` selects full-route vs addrtype ops based on `NFTA_FIB_RESULT`.
- Dependencies/configuration: tied to generic nft fib helpers (`nft_fib_init`, `nft_fib_dump`, `nft_fib_validate`, `nft_fib_store_result`), route lookup APIs, flowi4 construction, and nft packet metadata flags like `NFTA_FIB_F_IIF/OIF/DADDR/MARK`.
- Integration role: expression module registered as IPv4 `fib`, used by rulesets that need policy decisions based on FIB resolution or address classification.
- Risks: packet header pull failure yields `NFT_BREAK`; route lookup intentionally avoids setting `flowi4_oif` and filters device after lookup, which is subtle; zeronet/local multicast special cases can short-circuit normal lookup behavior.
- Study notes: there are two distinct semantics here: addrtype evaluation and actual FIB lookup. The `select_ops` split is the key architectural decision.

## `sources/bpf-next/net/ipv4/netfilter/nft_reject_ipv4.c`
- Purpose: nftables IPv4 `reject` expression wrapper around shared reject primitives.
- Important symbols: `nft_reject_ipv4_eval()` dispatches on `struct nft_reject.type` to `nf_send_unreach()` or `nf_send_reset()` and then forces verdict `NF_DROP`; expression ops delegate init/dump/validate to generic reject helpers.
- Dependencies/configuration: depends on generic reject metadata/policy from `nft_reject.h` and shared IPv4 send helpers from `nf_reject.h`.
- Integration role: registers nftables expression `reject` for `NFPROTO_IPV4`.
- Risks: unsupported reject types are silently ignored in the switch and still drop the packet; actual send behavior inherits all constraints from `nf_reject_ipv4.c`.
- Study notes: very thin file; most behavior lives in the shared reject core and generic nft reject parser.

## `sources/bpf-next/net/ipv4/netlink.c`
- Purpose: helper for rtnetlink route lookup request parsing of `ip_proto`.
- Important symbols: `rtm_getroute_parse_ip_proto()` accepts only TCP/UDP plus ICMP for `AF_INET` and ICMPv6 for `AF_INET6`, otherwise emits extack `"Unsupported ip proto"`.
- Dependencies/configuration: netlink attr parsing plus `CONFIG_IPV6` gating.
- Integration role: exported utility used by route-get netlink handlers elsewhere to validate L4 protocol selectors.
- Risks: deliberately narrow protocol allowlist; callers must handle `-EOPNOTSUPP`.
- Study notes: tiny but ABI-relevant because it defines accepted rtnetlink protocol values and extack text.

## `sources/bpf-next/net/ipv4/nexthop.c`
- Purpose: main generic nexthop object subsystem for IPv4/IPv6 routing: netlink CRUD, groups, resilient groups, notifier fanout, bucket management, device tracking, and per-net lifecycle.
- Important symbols/configuration: netlink policies `rtm_nh_policy_*`; object alloc/free paths (`nexthop_alloc`, `nexthop_create`, `nexthop_create_group`, `nexthop_free_rcu`); lookup and insertion (`nexthop_find_by_id`, `insert_nexthop`, `replace_nexthop`, `remove_nexthop`); notifier marshalling (`call_nexthop_notifiers`, `register_nexthop_notifier`); resilient hashing machinery (`nh_res_table_*`, bucket notify/migrate/upkeep); route-facing validators (`fib_check_nexthop`, `fib6_check_nexthop`); rtnetlink handlers for `RTM_*NEXTHOP` and `RTM_*NEXTHOPBUCKET`.
- Dependencies/configuration: heavy integration with rtnetlink, FIB/FIB6, lwtunnel encap, per-net namespaces, netdevice notifier events, RCU, workqueues, blocking notifier chains, and neighbor reachability. Resilient group behavior is configurable via bucket count, idle timer, and unbalanced timer.
- Integration role: central kernel control plane for reusable nexthop objects and groups referenced by IPv4/IPv6 routes and potentially offloaded by drivers via notifier APIs and HW flag APIs.
- Risks: concurrency is intricate, especially resilient-table mutations shared across RTNL writers, delayed work, and RCU readers; replacement/removal performs multi-stage notifier and rollback logic; user API validation is extensive but subtle; bucket migration can be vetoed by listeners unless forced, leaving mixed SW/HW state signaled via flags.
- Study notes: read in layers: 1) netlink parsing/validation, 2) single/group object creation, 3) replace/remove paths, 4) resilient-table upkeep. The resilient group logic is the hardest part and drives much of the file’s complexity.

## `sources/bpf-next/net/ipv4/ping.c`
- Purpose: implementation of IPv4/IPv6 “ping sockets” backed by ICMP Echo/Extended Echo rather than UDP/TCP ports.
- Important symbols: `ping_table` global hash and `ping_get_port()/ping_unhash()` manage Echo identifier allocation; `ping_lookup()` matches inbound packets by identifier, bound address, family, and device; `ping_init_sock()` enforces `ping_group_range`; `ping_bind()`/`ping_check_bind_addr()` implement privileged bind rules; `ping_err()` routes ICMP/ICMPv6 errors to sockets; `ping_v4_sendmsg()` constructs Echo requests; `ping_recvmsg()` returns raw received ICMP payload plus address/cmsg data; `ping_rcv()` demuxes received Echo replies/requests into the socket queue.
- Dependencies/configuration: depends on ICMP/ICMPv6 support, BPF cgroup connect hook, per-net `ping_group_range`, IPv4 routing/output helpers, and optional procfs registration for `/proc/net/icmp`.
- Integration role: provides the `PING` protocol implementation (`struct proto ping_prot`) used by ping sockets and exports helper hooks used by ICMP receive/error paths.
- Risks: identifier allocation uses a single global hash with spinlock; reuse semantics are intentionally odd and noted in comments; family-specific bind/address rules differ; send path assumes user-supplied ICMP header shape is valid after `ping_common_sendmsg()`.
- Study notes: unlike raw sockets, ping sockets hard-code allowed ICMP types and map the ICMP Echo ID to `inet_num`. The permission model is centered on group-range checks, not capability checks in this file.

## `sources/bpf-next/net/ipv4/proc.c`
- Purpose: `/proc/net` statistics output for IPv4 socket/memory state and SNMP/netstat counters.
- Important symbols: `sockstat_seq_show()` prints socket and fragment queue usage; large static `snmp_mib` tables define visible field names/order for IP/TCP/UDP/TcpExt/IpExt; `icmp_put()` and `icmpmsg_put()` emit ICMP aggregate and per-type counters; `snmp_seq_show_*()` and `netstat_seq_show()` assemble formatted proc output; `ip_proc_init_net()/exit_net()` register `sockstat`, `netstat`, and `snmp`.
- Dependencies/configuration: relies on per-net SNMP/statistics storage, seq_file/procfs helpers, MPTCP stats (`mptcp_seq_show`), and CPU-folding helpers for per-cpu counters.
- Integration role: user-visible monitoring surface for many IPv4 counters and socket inventory statistics.
- Risks: field ordering and naming are ABI-like for proc consumers; fallback paths exist when temporary buffer allocation fails; mixed 32/64-bit counter handling must match underlying statistic layout.
- Study notes: most of the file is data tables defining output schema. The formatting functions are straightforward but important because tools parse these exact lines.

## `sources/bpf-next/net/ipv4/protocol.c`
- Purpose: registration core for IPv4 protocol dispatch and offload tables.
- Important symbols: exported RCU arrays `inet_protos[]` and `inet_offloads[]`; `inet_add_protocol()/inet_del_protocol()` and `inet_add_offload()/inet_del_offload()` install/remove entries with `cmpxchg`; delete paths call `synchronize_net()`.
- Dependencies/configuration: minimal dependencies on net protocol/offload abstractions and synchronization primitives.
- Integration role: shared registry used by IPv4 protocol handlers and packet offload implementations.
- Risks: single slot per protocol number, no stacking; registration failure is just `-1`; callers must respect lifetime rules since deletion waits for network readers globally.
- Study notes: small but foundational. It is essentially a lockless publication API with RCU grace-period cleanup semantics.

## `sources/bpf-next/net/ipv4/raw.c`
- Purpose: IPv4 raw socket implementation, including socket hashing, input fanout, ICMP error delivery, send paths with and without `IP_HDRINCL`, socket options, ioctls, procfs, and per-net sysctl setup.
- Important symbols: `raw_v4_hashinfo` and `raw_hash_sk()/raw_unhash_sk()` manage socket lookup buckets; `raw_v4_match()` is the core match predicate; `raw_v4_input()`/`raw_local_deliver()` clone-deliver inbound packets; `raw_err()` and `raw_icmp_error()` propagate ICMP control-plane errors; `raw_sendmsg()` plus `raw_send_hdrinc()` implement transmit; `raw_bind()`, `raw_recvmsg()`, `raw_setsockopt()/raw_getsockopt()` expose userspace behavior; `raw_prot` defines the protocol ops.
- Dependencies/configuration: integrates with routing, XFRM policy, netfilter CT reset on delivery, IP options/cmsgs, multicast routing ioctls, procfs, and optional compat/ioctl paths.
- Integration role: protocol backend for `SOCK_RAW` over IPv4 and a delivery endpoint for the IPv4 protocol dispatcher.
- Risks: `IP_HDRINCL` bypasses kernel header construction and imposes strict user header validity checks; broadcast sends require `SOCK_BROADCAST`; receive path clones packets per matching socket and may drop under memory pressure; ICMP filtering only applies for ICMP raw sockets via `ICMP_FILTER`.
- Study notes: separate the two send modes early: header-included versus kernel-built. The receive path is classic BSD-style demux by protocol/address/device with packet cloning.

## `sources/bpf-next/net/ipv4/raw_diag.c`
- Purpose: SOCK_DIAG support for raw IPv4/IPv6 sockets, including lookup, dump, and optional destroy.
- Important symbols: `raw_get_hashinfo()` selects v4/v6 hash table; `raw_lookup()` adapts `inet_diag_req_v2` into raw-socket tuple matching; `raw_sock_get()` scans hash buckets and takes a reference; `raw_diag_dump_one()` and `raw_diag_dump()` emit diag messages; `raw_diag_get_info()` fills queue metrics; `raw_diag_handler` registers protocol `IPPROTO_RAW`; `__check_inet_diag_req_raw()` enforces layout compatibility between request structs.
- Dependencies/configuration: depends on inet_diag core, raw socket hash tables (`raw_v4_hashinfo`, optionally `raw_v6_hashinfo`), and optional `CONFIG_INET_DIAG_DESTROY`.
- Integration role: exposes raw socket state to `NETLINK_SOCK_DIAG` consumers and can destroy matching sockets when enabled.
- Risks: `raw_sock_get()` linearly scans all raw buckets; request ABI compatibility depends on the exact struct layout checked by `BUILD_BUG_ON`; filtering semantics differ for IPv4 and IPv6 through separate match helpers.
- Study notes: the aliasing of `inet_diag_req_v2.pad` as `sdiag_raw_protocol` is the key compatibility trick; the compile-time layout assertions are there to make that safe.
