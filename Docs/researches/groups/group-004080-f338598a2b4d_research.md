## `sources/bpf-next/net/ipv6/mcast.c`
Purpose: core IPv6 multicast/MLD implementation. It manages socket-level group membership, per-device multicast state, MLDv1/v2 query/report processing, source-specific multicast filters, timers/workqueues, procfs views, and per-net control sockets.

Important symbols/configuration: `__ipv6_sock_mc_join/drop`, `__ipv6_dev_mc_inc/dec`, `ip6_mc_source`, `ip6_mc_msfilter`, `inet6_mc_check`, `ipv6_chk_mcast_addr`, `mld_in_v1_mode`, `mld_process_v1/v2`, `mld_send_report`, `mld_send_cr`, `igmp6_event_query/report`, `ipv6_mc_init_dev/destroy_dev`, globals `sysctl_mld_max_msf`, `sysctl_mld_qrv`, defaults `MLD_QI_DEFAULT`, `MLD_QRI_DEFAULT`, `MLD_QRV_DEFAULT`. Locking is explicit via `idev->mc_lock`, RCU list traversal macros, spinlocks for queued skbs, and refcounting on `ifmcaddr6`.

Dependencies: heavy use of IPv6 core (`rt6_lookup`, `icmp6_dst_alloc`, `ipv6_get_lladdr`, `inet6_fill_ifmcaddr`), neighbor discovery (`ndisc_mc_map`), netfilter (`NF_HOOK` on outbound reports), workqueues, per-net raw sockets (`net->ipv6.igmp_sk`, `mc_autojoin_sk`), rtnetlink/procfs.

Integration role: this is the multicast control plane for IPv6 devices and sockets. Socket API operations translate into `ifmcaddr6` state on `inet6_dev`; received MLD queries/reports affect timers and suppression; emitted reports/leaves synchronize host membership with upstream routers and L2 multicast filters.

Risks: complex state machine across MLDv1 fallback, MLDv2 source filters, tomb lists, and delayed work; correctness depends on lock/RCU discipline and paired refcount bumps around delayed work; silent behavioral coupling to sysctls and per-device `force_mld_version`; large surface for race bugs during device teardown, socket close, or query/report requeueing.

Study notes: start from `ipv6_sock_mc_join/drop` and `__ipv6_dev_mc_inc/dec`, then trace source-filter mutation through `ip6_mc_add_src/del_src`, then read the receive path `igmp6_event_query/report` and worker handlers, then the transmit builders `mld_newpack/add_grec/mld_sendpack`. The procfs sections at the bottom are read-only observability helpers.

## `sources/bpf-next/net/ipv6/mcast_snoop.c`
Purpose: validates whether an skb is a sane IPv6 MLD packet for snooping consumers.

Important symbols/configuration: `ipv6_mc_check_mld` is the exported entry point. It stages validation through `ipv6_mc_check_ip6hdr`, `ipv6_mc_check_exthdrs`, `ipv6_mc_check_icmpv6`, and `ipv6_mc_check_mld_msg`; specialized checks cover `ipv6_mc_check_mld_reportv2` and `ipv6_mc_check_mld_query`.

Dependencies: IPv6 header parsing helpers (`ipv6_skip_exthdr`, `ipv6_transport_len`), MLD structs, checksum validation (`skb_checksum_validate`, `ip6_compute_pseudo`), and `ipv6_mc_may_pull`.

Integration role: shared front-end sanity filter for bridge or switch-style MLD snooping logic; it normalizes transport-header position and screens malformed packets before higher-level snoopers inspect message contents.

Risks: it is intentionally strict on hop-by-hop/ICMPv6 structure and link-local requirements, so any caller assuming “best effort parse” will get drops instead; checksum path may clone/trim skb (`skb_checksum_trimmed`) and callers must honor the contract about freeing returned skb if different.

Study notes: the file is small and linear; main value is understanding exact packet-shape assumptions for MLD snooping versus the fuller host-side MLD logic in `mcast.c`.

## `sources/bpf-next/net/ipv6/mip6.c`
Purpose: Mobile IPv6 support built on XFRM route-optimization headers and Mobility Header validation.

Important symbols/configuration: `mip6_mh_filter` validates MH length/proto and reports ICMP parameter problems; `mip6_destopt_*` implements Home Address destination option insertion/validation/reject reporting; `mip6_rthdr_*` implements Routing Header Type 2 insertion/validation; `mip6_report_rl_allow` rate-limits kernel mobility reports; two `xfrm_type` registrations expose `IPPROTO_DSTOPTS` and `IPPROTO_ROUTING` in `XFRM_MODE_ROUTEOPTIMIZATION`.

Dependencies: rawv6 MH filter registration, XFRM state/type APIs, ICMPv6, IPv6 option/routing header layouts, per-packet flow descriptors, and `km_report`.

Integration role: plugs Mobile IPv6 into the IPv6/XFRM pipeline, letting route optimization rewrite IPv6 source/destination addresses while carrying original addresses in mobility-specific extension headers.

Risks: correctness is tightly bound to header length calculations (`calc_padlen`, `x->props.header_len`) and in-place skb/header rewrites; reject/report path includes its own rate limiter keyed by timestamp/iif/src/dst; MH filtering rejects malformed traffic by generating ICMP parameter problems, so bugs here affect interop and security posture.

Study notes: read the two XFRM type objects first, then compare `*_input` vs `*_output` behavior to see the address-swapping model. `mip6_destopt_reject` is the most policy-heavy path.

## `sources/bpf-next/net/ipv6/ndisc.c`
Purpose: full IPv6 Neighbor Discovery implementation, including neighbor table operations, NS/NA/RS/RA/Redirect send/receive paths, option parsing, router discovery, proxy NDP hooks, per-net control socket setup, notifier handling, and sysctl integration.

Important symbols/configuration: global `nd_tbl` defines the IPv6 neighbor table; option parsing centers on `ndisc_parse_options`; send helpers include `ndisc_send_na/ns/rs/redirect` and `ndisc_send_skb`; receive dispatcher `ndisc_rcv` fans into `ndisc_recv_ns`, `ndisc_recv_na`, `ndisc_recv_rs`, `ndisc_router_discovery`, `ndisc_redirect_rcv`; table constructors `ndisc_constructor`, `pndisc_constructor/destructor`; config-sensitive behavior reads many `idev->cnf.*` flags such as `accept_ra_*`, `proxy_ndp`, `drop_unsolicited_na`, `suppress_frag_ndisc`, `ndisc_notify`, `accept_untracked_na`.

Dependencies: IPv6 core routing/address config, neighbor cache core, rtnetlink/procfs/sysctl, netfilter hooks for transmit, ICMPv6 utilities, multicast membership helpers (`ipv6_dev_mc_inc/dec`), and optional config blocks like route info or node type support.

Integration role: this is the control-plane backbone for IPv6 on-link reachability and router learning. It ties device events, address configuration, neighbor cache updates, and ICMPv6 message generation/validation together.

Risks: very stateful and policy-rich; subtle behavior changes are gated by per-device sysctls and compile-time options; receive paths mix cache mutation, DAD handling, proxy logic, and route installation, so validation bugs can become security issues; RA handling updates routing metrics, MTU, timers, and exports user options via netlink.

Study notes: first read `ndisc_parse_options` and `ndisc_rcv`; then inspect each receive handler separately. For transmit, `ndisc_alloc_skb` plus `ndisc_send_skb` are the common substrate. `nd_tbl` and constructors explain how neighbor entries are specialized for multicast, loopback, noarp, and proxy cases.

## `sources/bpf-next/net/ipv6/netfilter.c`
Purpose: IPv6-specific netfilter core helpers for rerouting and bridge fragmentation.

Important symbols/configuration: `ip6_route_me_harder` recomputes routing/xfrm for modified packets; `__nf_ip6_route` performs route lookup with optional strict interface semantics; `br_ip6_fragment` fragments bridged IPv6 packets, using either frag-list fast path or generic fragment generation.

Dependencies: IPv6 routing (`ip6_route_output`, `ip6_route_lookup`), XFRM, bridge internals (`BR_INPUT_SKB_CB`), defragmentation/fragmentation helpers, headroom expansion, and `nf_bridge_frag_data`.

Integration role: used by netfilter targets or bridge code after packet mangling/duplication/NAT-like operations that invalidate the existing route or require refragmentation before output.

Risks: sensitive to skb geometry, headroom, checksum state, and bridge metadata; `br_ip6_fragment` blackholes on many invalid MTU/header combinations by freeing skb and returning success-like `0`, which callers need to understand; reroute path must keep XFRM/session decoding aligned with any header edits.

Study notes: `ip6_route_me_harder` is the key post-mangle reroute hook; `br_ip6_fragment` is mostly transport plumbing around IPv6 fragment helpers.

## `sources/bpf-next/net/ipv6/netfilter/Kconfig`
Purpose: Kconfig surface for IPv6 netfilter, nftables IPv6 support, legacy ip6tables, matches, targets, NAT, logging, defrag, socket lookup, and tproxy.

Important symbols/configuration: top-level toggles `IP6_NF_IPTABLES_LEGACY`, `NF_TABLES_IPV6`, `IP6_NF_IPTABLES`, `NF_DEFRAG_IPV6`, then per-module options such as `IP6_NF_MATCH_*`, `IP6_NF_TARGET_*`, `NF_DUP_IPV6`, `NF_REJECT_IPV6`, `NFT_*_IPV6`. Several entries are compatibility selectors that simply pull in generic xtables functionality.

Dependencies: many options hinge on `NETFILTER_ADVANCED`, `NF_CONNTRACK`, `NFT_COMPAT`, `SECURITY`, or legacy xtables enablement.

Integration role: determines which code in `net/ipv6/netfilter/` is built and whether it is built-in or modular; also documents intended user-facing features and compatibility layers.

Risks: feature presence can differ significantly between legacy ip6tables and nftables paths; some options are backwards-compat wrappers rather than standalone implementations, so reading this file alone can overstate the amount of IPv6-specific code.

Study notes: use this file with the Makefile to map config symbols to object files. The nesting clearly separates nftables-only pieces from legacy ip6tables modules.

## `sources/bpf-next/net/ipv6/netfilter/Makefile`
Purpose: build map for IPv6 netfilter objects.

Important symbols/configuration: `obj-*` lines map config symbols to modules/objects; `nf_defrag_ipv6-y` is a composite object; order comment notes `ip6_tables.o` must link first among legacy tables.

Dependencies: directly mirrors the Kconfig symbols.

Integration role: tells which source file implements each IPv6 netfilter feature and which pieces are grouped into a single module.

Risks: link-order note matters for registration/availability assumptions in legacy ip6tables; composite objects can hide dependencies across files.

Study notes: this is the quickest index for correlating `CONFIG_*` to implementation files in this subset.

## `sources/bpf-next/net/ipv6/netfilter/ip6_tables.c`
Purpose: legacy ip6tables engine for IPv6. It handles table registration, rule translation/validation, packet traversal, socket option ABI, compat32 translation, counter management, and built-in targets.

Important symbols/configuration: fast path `ip6t_do_table`; match prefilter `ip6_packet_match`; user/kernel translation via `translate_table`, `find_check_entry`, `mark_source_chains`; userspace ABI via `do_ip6t_set_ctl`, `do_ip6t_get_ctl`, `get_info`, `get_entries`, `do_replace`, `do_add_counters`; registration helpers `ip6t_register_table`, `ip6t_unregister_table_*`; built-in targets `XT_STANDARD_TARGET` and `XT_ERROR_TARGET`.

Dependencies: xtables core, nf sockopt ABI, per-net proto init, compat layer, proc/module/capability helpers, IPv6 header parsing (`ipv6_find_hdr`), and many xt helper APIs for offsets, counters, and module lookup.

Integration role: central runtime for all legacy IPv6 ip6tables tables/modules. Table-specific modules register hooks and initial rule blobs against this engine.

Risks: high-complexity ABI translation code, especially compat mode and jump offset rewriting; traversal correctness depends on validated offsets and stack bounds; module refcounting is manual and spread across translation/cleanup/replace paths; packet fast path is performance critical and any extra work here affects all legacy IPv6 filtering.

Study notes: read `ip6t_do_table` first, then `translate_table` and `find_check_entry` to understand how userspace blobs become safe kernel rule graphs. The compat half is separate and can be skipped initially unless ABI work matters.

## `sources/bpf-next/net/ipv6/netfilter/ip6t_NPT.c`
Purpose: implements stateless IPv6 Network Prefix Translation targets `SNPT` and `DNPT` per RFC 6296.

Important symbols/configuration: `ip6t_npt_checkentry` validates prefix lengths and alignment and precomputes checksum `adjustment`; `ip6t_npt_map_pfx` rewrites prefix bits and adjusts a 16-bit word to preserve transport checksum neutrality; targets `ip6t_snpt_tg` and `ip6t_dnpt_tg` rewrite live packet addresses and embedded bounced IPv6 headers inside ICMPv6 errors.

Dependencies: xtables target registration, IPv6 prefix helpers, checksum helpers, ICMPv6 error detection/sending.

Integration role: a mangle-table target pair for prefix-only address translation without per-flow state.

Risks: checksum-neutral mapping logic is subtle and assumes a usable adjustment slot in the lower 64 bits; returns drop plus ICMP parameter problem if mapping fails; also rewrites nested IPv6 headers in ICMPv6 errors, so malformed assumptions here can break diagnostics.

Study notes: `ip6t_npt_map_pfx` is the core algorithm. Hook restrictions in the target registrations show intended directionality of source vs destination translation.

## `sources/bpf-next/net/ipv6/netfilter/ip6t_REJECT.c`
Purpose: legacy ip6tables `REJECT` target for IPv6.

Important symbols/configuration: `reject_tg6` maps user-selected reject modes to `nf_send_unreach6` or `nf_send_reset6`; `reject_tg6_check` rejects unsupported `ECHOREPLY` and enforces TCP-only use of `TCP_RESET`. Registered only for `filter` table local-in/forward/local-out hooks.

Dependencies: xtables target API and generic IPv6 reject helpers in `nf_reject.h`.

Integration role: terminal action for legacy IPv6 filter rules that want active rejection instead of silent drop.

Risks: semantics depend on proper rule proto qualification for `TCP_RESET`; the target always returns `NF_DROP` after possibly emitting a response.

Study notes: minimal wrapper around shared reject helpers; most behavior lives outside this file.

## `sources/bpf-next/net/ipv6/netfilter/ip6t_SYNPROXY.c`
Purpose: IPv6 `SYNPROXY` xtables target that intercepts TCP handshakes and uses syncookies.

Important symbols/configuration: `synproxy_tg6` validates TCP checksum, parses SYN options, sends synthetic SYN-ACKs for initial SYNs, and validates client ACKs; `synproxy_tg6_check` enforces TCP-only rules and acquires conntrack/synproxy per-net setup; `synproxy_tg6_destroy` tears that setup down.

Dependencies: xt_SYNPROXY ABI, netfilter conntrack, shared `nf_synproxy` helpers, IPv6 checksum helper `nf_ip6_checksum`.

Integration role: front-line anti-SYN-flood logic for IPv6 in local-in/forward hooks, offloading handshake establishment before packets reach the protected endpoint.

Risks: handshake correctness depends on option parsing and per-net synproxy init; target steals packets (`NF_STOLEN`) after transmitting synthetic responses, so hook ordering and conntrack expectations matter.

Study notes: the file is short because most protocol machinery is shared in `nf_synproxy`; focus on entry constraints and control flow for SYN vs ACK.

## `sources/bpf-next/net/ipv6/netfilter/ip6t_ah.c`
Purpose: xtables match for IPv6 Authentication Header parameters.

Important symbols/configuration: `ah_mt6` locates `NEXTHDR_AUTH`, reads `struct ip_auth_hdr`, computes `ipv6_authlen`, and matches SPI range, header length, and reserved-field expectations; `ah_mt6_check` validates inversion flags.

Dependencies: `ipv6_find_hdr`, `skb_header_pointer`, AH layout, xtables match API.

Integration role: lets legacy rules match IPsec AH traffic based on header contents.

Risks: parse failures often set `hotdrop`; matching on reserved bits or exact length is brittle against unexpected packet shapes but deliberate.

Study notes: similar pattern appears in other header-specific matches in this directory.

## `sources/bpf-next/net/ipv6/netfilter/ip6t_eui64.c`
Purpose: xtables match that checks whether an IPv6 source interface identifier matches the sender MAC-derived EUI-64.

Important symbols/configuration: `eui64_mt6` only supports Ethernet devices, requires a valid MAC header, reconstructs expected EUI-64 from `eth_hdr(skb)->h_source`, flips the U/L bit, inserts `ff:fe`, then compares with the low 64 bits of IPv6 source address.

Dependencies: Ethernet header helpers, IPv6 header access, xtables match API.

Integration role: niche policy match for environments expecting SLAAC/EUI-64-derived addresses to align with L2 identity.

Risks: only meaningful on non-privacy, EUI-64-style addressing; sets `hotdrop` if MAC header state is invalid; will not match many modern IPv6 deployments using stable-privacy or temporary addresses.

Study notes: compact, self-contained, and intentionally narrow in scope.

## `sources/bpf-next/net/ipv6/netfilter/ip6t_frag.c`
Purpose: xtables match for IPv6 Fragment header fields.

Important symbols/configuration: `frag_mt6` locates `NEXTHDR_FRAGMENT`, reads `struct frag_hdr`, and matches identification range plus flags for reserved bits, first fragment, MF, and non-MF; `frag_mt6_check` validates inversion flags.

Dependencies: IPv6 fragment header parsing via `ipv6_find_hdr`, xtables match API.

Integration role: allows filtering/policy based on IPv6 fragmentation metadata.

Risks: parse errors set `hotdrop`; reserved-bit and offset checks assume exact RFC-compliant encoding and may be used to drop malformed traffic.

Study notes: straightforward field matcher; useful to compare with `ip6t_ipv6header.c`, which only detects presence of fragment headers.

## `sources/bpf-next/net/ipv6/netfilter/ip6t_hbh.c`
Purpose: xtables matches for Hop-by-Hop (`hbh`) and Destination (`dst`) options headers.

Important symbols/configuration: common matcher `hbh_mt6` locates either `NEXTHDR_HOP` or `NEXTHDR_DEST` depending on which registration invoked it, checks overall header length, and optionally enforces an ordered list of option type/length pairs from `struct ip6t_opts`; `hbh_mt6_check` rejects unknown inversion flags and explicitly does not implement non-strict matching.

Dependencies: IPv6 extension-header helpers, xtables options ABI, two match registrations sharing one implementation.

Integration role: fine-grained filtering on IPv6 options headers for legacy ip6tables.

Risks: only strict option ordering is supported; malformed or truncated options can lead to false negatives or `hotdrop`; the implementation assumes linear stepping through TLVs and does not expose a more flexible “contains option anywhere” mode.

Study notes: note the alias `ip6t_dst` and the comment that match order in `hbh_mt6_reg` matters for choosing hop-by-hop vs destination header matching.

## `sources/bpf-next/net/ipv6/netfilter/ip6t_ipv6header.c`
Purpose: xtables match that checks for presence/combination of IPv6 extension headers.

Important symbols/configuration: `ipv6header_mt6` walks the extension-header chain, sets bitmasks like `MASK_HOPOPTS`, `MASK_ROUTING`, `MASK_FRAGMENT`, `MASK_AH`, `MASK_DSTOPTS`, `MASK_ESP`, `MASK_NONE`, `MASK_PROTO`, then compares against `ip6t_ipv6header_info` in exact or modeflag-driven matching modes; `ipv6header_mt6_check` validates hard-mode inversion encoding.

Dependencies: `nf_ip6_ext_hdr`, `skb_header_pointer`, IPv6 option/auth length helpers, xtables ABI.

Integration role: coarse header-presence filter, complementary to the more specific AH/frag/rt/hbh matches.

Risks: stops at `ESP` and `NEXTHDR_NONE` by design; malformed chains can set `hotdrop`; matching semantics differ between exact mode and masked mode.

Study notes: good entry point for understanding how the legacy matcher ecosystem distinguishes “header presence” from “header field content.”

## `sources/bpf-next/net/ipv6/netfilter/ip6t_mh.c`
Purpose: xtables match for IPv6 Mobility Header type.

Important symbols/configuration: `mh_mt6` requires non-fragment packets, reads `struct ip6_mh` at `par->thoff`, rejects invalid `ip6mh_proto != IPPROTO_NONE`, and matches header type range with optional inversion; `mh_mt6_check` validates inversion flags; registration pins `proto = IPPROTO_MH`.

Dependencies: Mobility Header definitions from `net/mip6.h`, xtables match API.

Integration role: filtering/policy hook for Mobile IPv6 signaling traffic.

Risks: truncation or invalid payload-proto causes `hotdrop`; no deeper validation of MH subtype-specific lengths here, unlike `mip6.c`’s rawv6 filter.

Study notes: this is a lightweight match layer, not the full mobility protocol validator.

## `sources/bpf-next/net/ipv6/netfilter/ip6t_rpfilter.c`
Purpose: IPv6 reverse-path filter xtables match.

Important symbols/configuration: `rpfilter_lookup_reverse6` constructs a reverse `flowi6` lookup keyed from packet source, honors flags like `XT_RPFILTER_VALID_MARK`, `XT_RPFILTER_LOOSE`, and `XT_RPFILTER_ACCEPT_LOCAL`, special-cases link-local and local routes, and compares resulting egress device to ingress; `rpfilter_mt` skips loopback and unspecified-source packets; `rpfilter_check` restricts use to `raw` or `mangle` tables.

Dependencies: IPv6 FIB/route lookup, l3mdev helpers, xt_rpfilter ABI.

Integration role: anti-spoofing / source-validation match for IPv6 ingress filtering.

Risks: semantics vary materially with flags and routing topology; local, link-local, and l3mdev cases are special-cased and easy to misread; the match relies on current routing state rather than packet metadata alone.

Study notes: focus on `rpfilter_lookup_reverse6`; the rest is policy scaffolding around it.

## `sources/bpf-next/net/ipv6/netfilter/ip6t_rt.c`
Purpose: xtables match for IPv6 Routing Header fields, especially Routing Header Type 0 style address lists.

Important symbols/configuration: `rt_mt6` locates `NEXTHDR_ROUTING`, checks `segments_left`, optional total header length, routing type, reserved field, and address list constraints; supports strict and “non-strict first” modes via `IP6T_RT_FST` / `IP6T_RT_FST_NSTRICT`; `rt_mt6_check` validates inversion flags, address count, and requires `--rt-type 0` when RT0-specific flags are used.

Dependencies: IPv6 routing header parsing, `ipv6_optlen`, xtables RT ABI.

Integration role: routing-header-aware filter for legacy ip6tables.

Risks: logic is tailored to classic routing headers and RT0-era semantics; packet truncation sets `hotdrop`; strict address-list matching can be fragile and less relevant on modern networks where RH0 is obsolete.

Study notes: the RT0-specific validation in `rt_mt6_check` is the key clue about intended usage.

## `sources/bpf-next/net/ipv6/netfilter/ip6t_srh.c`
Purpose: xtables match for Segment Routing Header (SRH), with revision 0 basic field matching and revision 1 SID-aware matching.

Important symbols/configuration: `srh_mt6` and `srh1_mt6` locate a routing header, require `type == IPV6_SRCRT_TYPE_4`, validate `segments_left <= first_segment`, then match next-header, hdrlen, segments-left, last-entry, tag, and in rev1 optionally previous/next/last SID addresses with masks; helper macro `NF_SRH_INVF` centralizes inversion logic. Two match registrations expose revisions 0 and 1.

Dependencies: SRv6 header definitions (`net/seg6.h`), IPv6 routing-header parsing, xtables SRH ABI.

Integration role: gives ip6tables policy visibility into SRv6 traffic structure and active SID progression.

Risks: field interpretation tracks SRH draft/renaming history (`first_segment` vs `last_entry`); SID offset calculations depend on SRH layout and current `segments_left`; no `hotdrop` on parse failures, mostly false-negative behavior.

Study notes: revision 1 is the more operationally useful variant because it understands PSID/NSID/LSID matching.

## `sources/bpf-next/net/ipv6/netfilter/ip6table_filter.c`
Purpose: legacy IPv6 `filter` table module and per-net bootstrap.

Important symbols/configuration: static table descriptor `packet_filter` for `INPUT/FORWARD/OUTPUT`; module parameter `forward` controls default FORWARD policy; `ip6table_filter_table_init` allocates the initial table and patches the second standard target verdict to match the module parameter; per-net init/exit register and unregister the table via `ip6t_register_table` and `ip6t_unregister_table_*`; hook ops are built from `xt_hook_ops_alloc(..., ip6t_do_table)`.

Dependencies: generic `ip6_tables.c` engine and xtables template infrastructure.

Integration role: concrete instantiation of the standard IPv6 filter table on top of the generic ip6tables engine.

Risks: unusual optimization in `ip6table_filter_net_init` skips explicit table init when `forward` is true, relying on template behavior; the module parameter affects only default FORWARD policy, which is easy to miss.

Study notes: this is representative of how specific legacy tables wrap the shared `ip6_tables` core with a table descriptor and bootstrap rules.
