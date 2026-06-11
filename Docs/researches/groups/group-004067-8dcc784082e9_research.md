## `sources/bpf-next/net/ipv4/ipmr.c`
- Purpose: IPv4 multicast routing core. It manages per-net multicast routing tables (`mr_table`), VIFs, multicast forwarding cache entries (MFCs), unresolved-route upcalls to user space, PIM register handling, `/proc` views, rtnetlink operations, and socket/ioctl control plane entry points.
- Important symbols: `mrt_lock` protects VIF table and mroute socket state; `mfc_unres_lock` protects unresolved MFC queue; `ipmr_rules_init()` / `ipmr_notifier_init()` install per-net routing-rule and fib notifier plumbing; `vif_add()` / `vif_delete()` manage multicast virtual interfaces; `ipmr_mfc_add()` / `ipmr_mfc_delete()` manage resolved cache entries; `ip_mr_input()` / `ip_mr_output()` are the main forwarding hooks; `ipmr_cache_unresolved()` / `ipmr_cache_report()` bridge cache misses to mrouted/netlink.
- Dependencies: heavily relies on generic multicast-routing helpers from `mroute_base.h`/`mr_*` APIs, fib rules, rtnetlink, RCU, rhashtable, timers, netdevice lifecycle, IGMP/PIM headers, and raw IGMP sockets. Optional behavior is gated by `CONFIG_IP_MROUTE_MULTIPLE_TABLES`, `CONFIG_IP_PIMSM_V1`, `CONFIG_IP_PIMSM_V2`, `CONFIG_PROC_FS`, and `CONFIG_NET_SWITCHDEV`.
- Integration role: this is the IPv4-specific front-end around shared mr-table infrastructure. User space programs configure it via `setsockopt(MRT_*)`, `ioctl(SIOCGET*)`, and rtnetlink route/link messages; packet path calls it from IPv4 multicast input/output processing; it also emits fib/vif/MFC notifications and route-cache reports over rtnetlink.
- Risks: concurrency is subtle because resolved state is mostly RCU-read-side while unresolved state uses a separate spinlock and netdevice lifetime spans RTNL + RCU + tracker refs; several WRITE_ONCE/READ_ONCE pairs are critical for `mroute_reg_vif_num` and `maxvif`; cache-miss queue length is intentionally capped (`qlen > 3`), so overload drops are expected; forwarding correctness depends on parent-VIF consistency and TTL threshold programming from user space.
- Study notes: follow one control-flow at a time: `MRT_INIT` -> `MRT_ADD_VIF`/`MRT_ADD_MFC`, then packet miss path `ip_mr_input()` -> `ipmr_cache_unresolved()` -> userspace add -> `ipmr_cache_resolve()`. The multiple-tables branch mostly swaps single-pointer access for fib-rule-selected table lookup.

## `sources/bpf-next/net/ipv4/ipmr_base.c`
- Purpose: shared multicast-routing helpers used by IPv4 and IPv6 implementations, mainly table allocation/free, generic MFC lookup helpers, seq-file iteration, netlink dump helpers, and route serialization.
- Important symbols: `vif_device_init()` initializes common VIF fields except publishing `dev`; `mr_table_alloc()` / `mr_table_free()` wrap common table lifecycle and rhashtable setup/async teardown; `mr_mfc_find_parent()`, `mr_mfc_find_any_parent()`, and `mr_mfc_find_any()` implement lookup variants; `mr_fill_mroute()` serializes MFC state to rtnetlink; `mr_table_dump()` / `mr_rtm_dumproute()` / `mr_dump()` provide generic dump/notification walkers.
- Dependencies: `linux/mroute_base.h`, `rhltable`, `RCU`, seq-file, rtnetlink attribute builders, and the caller-supplied `mr_table_ops` callbacks/data.
- Integration role: `ipmr.c` supplies IPv4-specific hash parameters, table insertion callback, timer callback, and fill wrappers; shared code centralizes logic so IPv4 and IPv6 multicast routing expose similar dump/find behavior.
- Risks: lookup helpers assume caller-side locking/RCU context; `mr_fill_mroute()` returns `-ENOENT` for unresolved entries and callers must treat that specially; async `queue_rcu_work()` teardown means readers may observe tables until grace periods/work completion finish.
- Study notes: this file is the abstraction boundary. If `ipmr.c` looks large, many generic behaviors reduce to calls into these helpers.

## `sources/bpf-next/net/ipv4/metrics.c`
- Purpose: parses IPv4 route metrics netlink attributes into internal `dst_metrics`.
- Important symbols: `ip_metrics_convert()` validates/normalizes `RTAX_*` attributes, resolves congestion-control names via `tcp_ca_get_key_by_name()`, clamps MTU/MSS/hoplimit, and sets `DST_FEATURE_ECN_CA` when needed; `ip_fib_metrics_init()` returns either shared defaults or a refcounted allocated metrics block.
- Dependencies: rtnetlink metric attribute layout, TCP congestion-control registry, `dst_default_metrics`, and extack for precise error reporting.
- Integration role: likely used during IPv4 FIB route insertion/update paths to convert netlink `RTA_METRICS` into the stored per-route metrics object.
- Risks: correctness depends on `RTAX_*` numbering and array indexing (`metrics[type - 1]`); semantic validation for `RTAX_CC_ALGO` is delegated to TCP CA lookup, so unsupported algorithms fail route creation.
- Study notes: this is a narrow translation layer, not a metrics consumer.

## `sources/bpf-next/net/ipv4/netfilter.c`
- Purpose: IPv4-specific netfilter routing helpers.
- Important symbols: `ip_route_me_harder()` redoes IPv4 routing after packet mutation, updates `skb->dst`, optionally re-runs XFRM lookup, and ensures sufficient L2 headroom; `nf_ip_route()` is a small helper that resolves a route for a generic `flowi`.
- Dependencies: routing (`ip_route_output_key`), flow dissection (`fib4_rules_early_flow_dissect`), XFRM session decode/lookup, skb dst management, and IPv4 header parsing.
- Integration role: `iptable_mangle` and NAT/mangle targets rely on `ip_route_me_harder()` when they alter addresses/TOS/mark and need the packet rerouted consistently.
- Risks: route recalculation uses current packet header state, so targets that partially mutate packet metadata must leave it internally consistent first; XFRM can replace the destination after routing, changing final egress semantics.
- Study notes: this file is small but operationally important because policy-routing and transformed packets depend on it after netfilter rewrites.

## `sources/bpf-next/net/ipv4/netfilter/Kconfig`
- Purpose: Kconfig surface for IPv4 netfilter, legacy iptables/arptables pieces, nf_tables IPv4 support toggles, NAT helpers, logging, duplication, and ARP support.
- Important configuration: `IP_NF_IPTABLES_LEGACY` gates classic iptables backend; `NF_TABLES_IPV4`, `NFT_*_IPV4` gate nftables IPv4 features; `IP_NF_FILTER`, `IP_NF_MANGLE`, `IP_NF_NAT`, `IP_NF_RAW`, `IP_NF_SECURITY` map to traditional tables; `IP_NF_ARPTABLES`, `IP_NF_ARPFILTER`, `IP_NF_ARP_MANGLE` cover ARP rules; `NF_DEFRAG_IPV4`, `NF_DUP_IPV4`, `NF_SOCKET_IPV4`, `NF_TPROXY_IPV4` enable helper subsystems.
- Dependencies: many symbols are thin compatibility selectors over generic xtables/nftables/conntrack features rather than standalone implementations.
- Integration role: this file determines which modules in the adjacent `Makefile` build and which compatibility layers exist in a given kernel.
- Risks: several entries are compatibility shims with defaults based on advanced/non-advanced mode; enabling legacy and nft backends together is supported but increases code surface and user-space ambiguity.
- Study notes: useful for mapping source files to build conditions before reading implementation.

## `sources/bpf-next/net/ipv4/netfilter/Makefile`
- Purpose: build map from config symbols to IPv4 netfilter object files/modules.
- Important entries: ties `CONFIG_IP_NF_*` and `CONFIG_NF_*_IPV4` to legacy iptables/arptables cores, per-table modules, matches/targets, defrag, NAT helpers, and nftables IPv4 helpers; `nf_nat_snmp_basic` is a composed object with generated ASN.1 output.
- Dependencies: Kconfig symbol names must match; generated header dependency for `nf_nat_snmp_basic_main.o` is explicit.
- Integration role: this is the concrete compilation manifest for the subset under `net/ipv4/netfilter`.
- Risks: module composition for helpers like SNMP is slightly nontrivial; duplicate-sounding symbols (`NF_DUP_IPV4` vs `NFT_DUP_IPV4`) map to different modules.
- Study notes: use it to understand which files are standalone modules versus core support code.

## `sources/bpf-next/net/ipv4/netfilter/arp_tables.c`
- Purpose: ARP equivalent of `ip_tables.c`: rule-table interpreter, userspace table replacement/get APIs, compat translation, target registration, and per-net xtables protocol init for `NFPROTO_ARP`.
- Important symbols: `arpt_do_table()` is the hot-path rule walker; `arp_packet_match()` implements ARP header/device/IP matching; `translate_table()` validates userspace rule blobs and resolves targets; `do_replace()` / `do_add_counters()` handle setsockopt mutations; compat helpers translate 32-bit user layouts; `arpt_register_table()` installs builtin ARP tables and hooks.
- Dependencies: xtables core, `struct arpt_entry` ABI, per-cpu counters/recseq, sockopt interface (`ARPT_SO_*`), module/target lookup, and optional `CONFIG_NETFILTER_XTABLES_COMPAT`.
- Integration role: base engine used by `arptable_filter` and `arpt_mangle`; exposes stable userspace ABI for arptables-legacy.
- Risks: userspace-provided table blobs undergo complex validation and chain-marking; mistakes here are ABI/security-sensitive. The evaluator depends on packet linearization being sufficient for `arp_hdr_len(dev)` and on correct jump-stack sizing.
- Study notes: structurally mirrors `ip_tables.c`, so reading one helps with the other; main ARP-specific logic is in `arp_packet_match()` and ABI structs.

## `sources/bpf-next/net/ipv4/netfilter/arpt_mangle.c`
- Purpose: ARP target module that rewrites ARP payload fields.
- Important symbols: `target()` conditionally rewrites sender/target hardware and protocol addresses after `skb_ensure_writable()`; `checkentry()` validates flag mask and accepted terminal verdict (`NF_DROP`, `NF_ACCEPT`, `XT_CONTINUE`); `arpt_mangle_reg` registers the `"mangle"` target.
- Dependencies: `struct arpt_mangle` ABI, ARP header layout, device type checks for FireWire special-casing, xtables target registration.
- Integration role: optional target plugged into `arp_tables` rule evaluation, typically from `arptables` mangle rules.
- Risks: payload parsing trusts ARP header `ar_hln`/`ar_pln` after bounds checks; FireWire (`ARPHRD_IEEE1394`) deliberately blocks target-side target-address rewrites.
- Study notes: simple module; almost all behavior is byte-level packet surgery.

## `sources/bpf-next/net/ipv4/netfilter/arptable_filter.c`
- Purpose: defines the builtin ARP `filter` table module.
- Important symbols: `packet_filter` declares valid hooks (`IN`, `OUT`, `FORWARD`); `arptable_filter_table_init()` allocates initial table and registers it; per-net exit hooks unregister it safely; module init registers the table template and allocates netfilter hook ops via `xt_hook_ops_alloc()`.
- Dependencies: `arp_tables.c` core exports (`arpt_alloc_initial_table`, `arpt_register_table`, `arpt_do_table`), xtables template support, per-net subsystem registration.
- Integration role: this is the concrete legacy `arptables` filter table instance layered on the generic ARP rule engine.
- Risks: mostly lifecycle wiring; failure paths must unregister template and free hook ops in the right order.
- Study notes: compare with `iptable_filter.c`; it is the ARP analogue with much less special logic.

## `sources/bpf-next/net/ipv4/netfilter/ip_tables.c`
- Purpose: legacy IPv4 iptables core: packet interpreter, rule/match/target validation, userspace replace/get ABI, compat translation, per-net xtables protocol init, and table registration helpers used by concrete table modules.
- Important symbols: `ipt_do_table()` is the hot-path evaluator over `struct ipt_entry`; `ip_packet_match()` handles fast header/interface/protocol/fragment checks; `translate_table()` validates and resolves a user-supplied ruleset; `find_check_match()` / `check_target()` bind xt matches/targets; `do_replace()` / `do_add_counters()` implement setsockopt mutation; compat path translates 32-bit layouts; `ipt_register_table()` and unregister helpers manage builtin tables.
- Dependencies: xtables core, socket option ABI (`IPT_SO_*`), per-cpu counters, jump-stack logic, optional `CONFIG_NETFILTER_XT_TARGET_TRACE` tracing, optional `CONFIG_NETFILTER_XTABLES_COMPAT`, and many target/match modules loaded on demand.
- Integration role: foundational engine behind `iptable_filter`, `iptable_mangle`, `iptable_nat`, `iptable_raw`, and `iptable_security`; also exports symbols used by other IPv4 netfilter modules.
- Risks: very ABI- and concurrency-sensitive. Userspace table blobs are validated in multiple passes; chain-source marking prevents loops; evaluator uses per-cpu jump stacks and recorder seqcounts, so stack sizing and counter snapshots matter. NAT/mangle modules assume this engine preserves skb/header coherence.
- Study notes: the file splits cleanly into three concerns: hot-path evaluator, ruleset validation/translation, and userspace ABI/compat plumbing.

## `sources/bpf-next/net/ipv4/netfilter/ipt_ECN.c`
- Purpose: iptables mangle target for modifying IPv4 ECN bits in IP and TCP headers.
- Important symbols: `set_ect_ip()` rewrites IP TOS ECN bits and updates IP checksum; `set_ect_tcp()` rewrites TCP `ECE`/`CWR` bits and updates transport checksum; `ecn_tg()` dispatches both operations; `ecn_tg_check()` validates configuration and requires TCP protocol match when TCP bits are requested.
- Dependencies: writable skb helpers, IPv4/TCP header access, checksum replacement helpers, `struct ipt_ECN_info` target ABI, xtables target registration.
- Integration role: target module for `"mangle"` table rules.
- Risks: writable-header assumptions are explicit and failure drops the packet; TCP edits require a non-fragmented, sufficiently present TCP header. Validation quality depends on the meaning of `IPT_ECN_OP_MASK` from the ABI header.
- Study notes: good small example of safe header mutation with checksum repair.

## `sources/bpf-next/net/ipv4/netfilter/ipt_REJECT.c`
- Purpose: iptables `REJECT` target for IPv4.
- Important symbols: `reject_tg()` maps configured reject type to ICMP unreachable generation or TCP reset via `nf_send_reset()`; `reject_tg_check()` bans obsolete `ECHOREPLY` and enforces TCP-only use for `IPT_TCP_RESET`; target is limited to `LOCAL_IN`, `FORWARD`, and `LOCAL_OUT` hooks in the `"filter"` table.
- Dependencies: xtables target ABI, IPv4 ICMP helpers from `nf_reject`, optional bridge-netfilter include path, skb hook context.
- Integration role: standard terminal target used by legacy iptables filter rules.
- Risks: response generation depends on current hook and packet properties; invalid table/protocol combinations are blocked only at rule-load time, so ABI validation is important.
- Study notes: the module is mostly a thin mapping layer over generic reject helpers.

## `sources/bpf-next/net/ipv4/netfilter/ipt_SYNPROXY.c`
- Purpose: IPv4 xtables `SYNPROXY` target to terminate client handshake with syncookies before forwarding/conntracking the real backend connection.
- Important symbols: `synproxy_tg4()` validates TCP checksum, parses SYN options, sends SYNACK cookie replies for initial SYNs, and validates final ACKs; `synproxy_tg4_check()` requires TCP rules and acquires conntrack + per-net synproxy state; `synproxy_tg4_destroy()` releases that state.
- Dependencies: conntrack namespace refcounting, generic synproxy helpers (`nf_synproxy_*`), xtables target ABI, TCP header parsing.
- Integration role: target module for INPUT/FORWARD chains where SYN flood protection is desired.
- Risks: correctness depends on TCP option parsing and checksum validation; module lifecycle must pair per-net synproxy init/fini with conntrack namespace gets/puts.
- Study notes: this is stateful compared with most targets; read alongside generic `nf_synproxy` code if deeper behavior matters.

## `sources/bpf-next/net/ipv4/netfilter/ipt_ah.c`
- Purpose: iptables match for IPsec AH SPI ranges.
- Important symbols: `ah_mt()` rejects fragments, safely fetches `struct ip_auth_hdr`, and range-matches `spi` via `spi_match()`; `ah_mt_check()` validates inversion flags; match is pinned to `IPPROTO_AH`.
- Dependencies: xtables match registration, AH header layout, skb header accessor helpers.
- Integration role: optional match extension for legacy iptables rules involving AH traffic.
- Risks: truncated packets set `hotdrop`, so malformed traffic is dropped rather than merely not matching.
- Study notes: extremely focused module with clear protocol-specific matching semantics.

## `sources/bpf-next/net/ipv4/netfilter/ipt_rpfilter.c`
- Purpose: IPv4 reverse-path-filter xtables match.
- Important symbols: `rpfilter_mt()` builds a reverse lookup `flowi4` from packet source/destination, mark, DSCP, and l3mdev, then calls `rpfilter_lookup_reverse()`; `rpfilter_lookup_reverse()` requires a unicast/local result and matching egress device unless loose mode is enabled; `rpfilter_check()` restricts use to `"raw"` or `"mangle"` tables and validates flags.
- Dependencies: FIB lookup (`fib_lookup`), nexthop-device check (`fib_info_nh_uses_dev`), xtables match ABI, routing scopes/types, l3mdev support.
- Integration role: firewall-time anti-spoofing primitive, mainly on PREROUTING.
- Risks: semantics depend on routing table state, marks, and VRF/l3mdev context; zero-net and loopback cases are explicitly special-cased and easy to overlook in policy review.
- Study notes: this is a routing-aware match, not just packet-header inspection.

## `sources/bpf-next/net/ipv4/netfilter/iptable_filter.c`
- Purpose: concrete legacy IPv4 `filter` table module.
- Important symbols: `packet_filter` defines valid hooks (`LOCAL_IN`, `FORWARD`, `LOCAL_OUT`); module parameter `forward` changes the default FORWARD policy in the bootstrap ruleset; `iptable_filter_table_init()` patches that initial rule before registration.
- Dependencies: `ip_tables.c` exports, xtables template/hook-op helpers, per-net table lifecycle.
- Integration role: supplies the standard iptables filter table instance.
- Risks: `forward` is module-load-time behavior affecting default policy and per-net initialization path; if `forward` remains true, `iptable_filter_net_init()` skips extra table init because the xtables template path handles normal creation.
- Study notes: small wrapper around the generic iptables engine with one policy customization.

## `sources/bpf-next/net/ipv4/netfilter/iptable_mangle.c`
- Purpose: concrete IPv4 `mangle` table module plus LOCAL_OUT reroute handling.
- Important symbols: `ipt_mangle_out()` snapshots source/dest/mark/TOS, runs `ipt_do_table()`, and calls `ip_route_me_harder()` if any routing-relevant field changed; `iptable_mangle_hook()` uses that path only for `NF_INET_LOCAL_OUT`.
- Dependencies: `ip_tables.c`, `ip_route_me_harder()` from `netfilter.c`, xtables template/hook-op helpers.
- Integration role: provides the legacy mangle table and ensures modified locally generated packets get rerouted correctly.
- Risks: reroute trigger is broad but deliberate; any target that mutates these fields can change egress, XFRM, or policy routing outcome after the table returns.
- Study notes: the extra LOCAL_OUT logic is the main reason this file exists separately from the generic table wrapper pattern.

## `sources/bpf-next/net/ipv4/netfilter/iptable_nat.c`
- Purpose: concrete legacy IPv4 `nat` table module with NAT-core hook registration.
- Important symbols: `nf_nat_ipv4_table` defines hooks; `ipt_nat_register_lookups()` clones `nf_nat_ipv4_ops`, binds `priv` to the installed table, and registers each hook through NAT core (`nf_nat_ipv4_register_fn()`); `iptable_nat_table_init()` registers the table itself via `ipt_register_table(..., NULL)` and then installs NAT lookup hooks.
- Dependencies: generic `ip_tables.c` engine, NAT core (`nf_nat`), per-net generic storage (`iptable_nat_net_id`), per-net subsystem registration.
- Integration role: unlike filter/mangle/raw/security, NAT does not use `xt_hook_ops_alloc`; it registers through NAT core so translation happens at the proper priorities and lifecycle.
- Risks: two-layer setup means table registration can succeed while hook registration fails, requiring explicit rollback; hook memory is RCU-freed because unregister may overlap readers.
- Study notes: this is the clearest example of a concrete table module that cannot use the default xtables hook-registration path.

## `sources/bpf-next/net/ipv4/netfilter/iptable_raw.c`
- Purpose: concrete IPv4 `raw` table module.
- Important symbols: module parameter `raw_before_defrag` selects between normal `NF_IP_PRI_RAW` and earlier `NF_IP_PRI_RAW_BEFORE_DEFRAG`; `iptable_raw_table_init()` chooses the table definition accordingly; module init registers template and hook ops for the chosen priority.
- Dependencies: `ip_tables.c`, xtables template/hook-op helpers, netfilter hook priority constants.
- Integration role: provides the raw table, especially for early NOTRACK/TRACE decisions.
- Risks: `raw_before_defrag` materially changes when rules see fragments versus reassembled packets; module exit always unregisters `&packet_raw`, so correctness relies on xt template internals tolerating the chosen table identity.
- Study notes: the priority switch is the main behavior to track here.

## `sources/bpf-next/net/ipv4/netfilter/iptable_security.c`
- Purpose: concrete IPv4 `security` table module for MAC/security policy separation.
- Important symbols: `security_table` defines LOCAL_IN/FORWARD/LOCAL_OUT hooks at `NF_IP_PRI_SECURITY`; init/exit follow the standard xtables template plus hook-op pattern.
- Dependencies: `ip_tables.c`, xtables helpers, LSM/MAC policy userspace expecting the security table.
- Integration role: standard legacy security table instance layered over the generic iptables engine.
- Risks: minimal in this wrapper; semantics come from installed rules and hook priority relative to other tables.
- Study notes: almost identical to `iptable_filter.c` minus policy tweaks.

## `sources/bpf-next/net/ipv4/netfilter/nf_defrag_ipv4.c`
- Purpose: shared IPv4 defragmentation support module for netfilter/conntrack users.
- Important symbols: `ipv4_conntrack_defrag()` runs on PREROUTING and LOCAL_OUT, skips sockets marked `NODEFRAG`, tracked-loopback cases, and untracked packets where appropriate, then calls `ip_defrag()` for fragmented packets; `nf_defrag_ipv4_enable()` / `nf_defrag_ipv4_disable()` refcount per-net hook registration; `nf_ct_defrag_user()` chooses defrag-user namespace based on hook, bridge prerouting, and conntrack zone.
- Dependencies: IP defrag core, conntrack and conntrack-zone helpers, bridge netfilter detection, per-net subsystem state, RCU-exported `nf_defrag_v4_hook`.
- Integration role: provides an on-demand defrag service that conntrack/NAT/raw-before-defrag consumers can enable per netns.
- Risks: refcount overflow is explicitly checked; user-id selection for fragment queues must remain stable across bridge and conntrack-zone cases to avoid cross-flow confusion.
- Study notes: important for understanding why raw-table priority and conntrack interaction matter for fragmented IPv4 traffic.

## `sources/bpf-next/net/ipv4/netfilter/nf_dup_ipv4.c`
- Purpose: helper that clones and reroutes an IPv4 packet copy to an alternate gateway/output interface.
- Important symbols: `nf_dup_ipv4_route()` resolves a route to the duplicate destination and installs it into the clone; `nf_dup_ipv4()` copies the skb, clears conntrack association, forces `IP_DF`, decrements TTL for ingress-side hooks, guards against recursion with `current->in_nf_duplicate`, and transmits the clone via `ip_local_out()`.
- Dependencies: routing, skb clone/head state, conntrack reset helpers, IPv4 output path, current-task recursion flag.
- Integration role: shared backend for duplication features such as xt_TEE or nftables dup for IPv4.
- Risks: duplication is best-effort and silently drops the clone on reroute failure; TTL decrement only on PRE_ROUTING/LOCAL_IN is deliberate loop mitigation but changes observable packet behavior.
- Study notes: packet copy intentionally becomes untracked to avoid polluting the original connection’s accounting/state.

## `sources/bpf-next/net/ipv4/netfilter/nf_nat_h323.c`
- Purpose: NAT helper for H.323 control/data channels, rewriting embedded addresses/ports in H.225/H.245 payloads and installing related expectations.
- Important symbols: low-level `set_addr()` rewrites embedded transport addresses inside TCP/UDP payloads using NAT mangle helpers; protocol-specific wrappers (`set_h225_addr`, `set_h245_addr`) feed it structure offsets; `nat_rtp_rtcp()`, `nat_t120()`, `nat_h245()`, `nat_q931()`, and `nat_callforwarding()` allocate/refresh expectations and rewrite payloads; `ip_nat_q931_expect()` / `ip_nat_callforwarding_expect()` customize follow-on NAT setup; module init installs `nfct_h323_nat_hook` and registers helper expectfns.
- Dependencies: conntrack expectations/helpers, NAT payload manglers, H.323 parser structs/functions from `nf_conntrack_h323.h`, TCP/UDP header access, RCU hook publication.
- Integration role: optional application-layer NAT helper that allows legacy H.323 signaling to survive address/port translation by synchronizing control-channel payload rewrites with related-flow expectations.
- Risks: complex, stateful, protocol-parser-heavy code. Many failure paths log and return partial success/failure; expectation exhaustion or port-allocation failure degrades functionality. Payload rewrite correctness depends on parser offsets and skb linearization after mangle helpers.
- Study notes: this is application-protocol NAT glue, not generic NAT logic. Follow one helper path, such as Q.931 or RTP/RTCP, end-to-end to understand the pattern.
