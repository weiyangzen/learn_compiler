## `sources/bpf-next/net/netfilter/nf_conntrack_ovs.c`
- Purpose: exported helper utilities for OVS/TC conntrack paths: invoke application helpers, attach helpers, trim network-layer padding, and defragment packets before higher-layer tracking.
- Important symbols/config: `nf_ct_helper()`, `nf_ct_add_helper()`, `nf_ct_skb_network_trim()`, `nf_ct_handle_fragments()`. `CONFIG_NF_NAT` gates NAT-helper acquisition; `CONFIG_NF_DEFRAG_IPV6` gates IPv6 fragment gather.
- Dependencies/integration: uses conntrack helper extension state (`nfct_help()`), seq-adjust (`nf_ct_seq_adjust()`), IPv4/IPv6 header walkers, and defrag engines (`ip_defrag`, `nf_ct_frag6_gather`). Exported GPL symbols make this a utility layer rather than a standalone hook owner.
- Risks/study notes: `proto` is reused as both family and L4 protocol inside `nf_ct_helper()`, which is easy to misread. IPv6 helper dispatch silently accepts packets when extension-header parsing fails. Fragment handling transfers ownership semantics to callers via `0`/`-EINPROGRESS`/other-error contract and may free `skb` on failure.

## `sources/bpf-next/net/netfilter/nf_conntrack_pptp.c`
- Purpose: PPTP conntrack helper module that tracks the TCP control channel, maintains PPTP session/call state, and creates GRE expectations for data channels.
- Important symbols/config: exported `nf_nat_pptp_hook`; state handlers `pptp_inbound_pkt()`, `pptp_outbound_pkt()`, `exp_gre()`, `pptp_destroy_siblings()`, `conntrack_pptp_help()`. `pptp_exp_policy` allows two GRE expectations. NAT integration is conditional through the hook and `IPS_NAT_MASK`.
- Dependencies/integration: depends on helper private data `struct nf_ct_pptp_master`, GRE conntrack/keymap support, expectation APIs, and optional NAT callback rewriting. Registered as helper `"pptp"` for IPv4/TCP port `PPTP_CONTROL_PORT`.
- Risks/study notes: file-level comments explicitly admit two limits: it assumes control flows PNS->PAC and supports only one call per session. Many “invalid” control messages only log and return `NF_ACCEPT`, so tracking errors do not actively block traffic. State updates are serialized by global `nf_pptp_lock`.

## `sources/bpf-next/net/netfilter/nf_conntrack_proto.c`
- Purpose: central conntrack protocol glue for IPv4/IPv6/bridge hook registration, helper/seqadj invocation at confirm time, `SO_ORIGINAL_DST` socket options, and per-net enable/disable logic.
- Important symbols/config: `nf_ct_l4proto_find()`, `nf_confirm()`, IPv4/IPv6 `*_conntrack_ops`, `getorigdst()`/`ipv6_getorigdst()`, `nf_ct_netns_get()/put()`, bridge register/unregister. Feature paths are gated by `CONFIG_SYSCTL`, `CONFIG_IPV6`, `CONFIG_NF_CT_PROTO_*`, and bridge support.
- Dependencies/integration: sits between netfilter hook registration and per-L4 trackers (`tcp`, `udp`, `icmp`, `gre`, etc.). It also enables defrag helpers, bridge conntrack hooks, and resets some TCP window state when hooks are first enabled.
- Risks/study notes: `nf_confirm()` skips helper/seqadj work for VRF postrouting and `IP_CT_RELATED_REPLY`. Bridge enablement uses `request_module("nf_conntrack_bridge")` with a retry path. `getorigdst*()` only support TCP/SCTP and read live socket fields under `lock_sock()`.

## `sources/bpf-next/net/netfilter/nf_conntrack_proto_generic.c`
- Purpose: generic fallback L4 protocol definition plus optional netlink timeout serialization for protocols without specialized trackers.
- Important symbols/config: default timeout `nf_ct_generic_timeout = 600*HZ`, per-net initializer `nf_conntrack_generic_init_net()`, and `nf_conntrack_l4proto_generic` with `.allow_clash = true`.
- Dependencies/integration: plugs into `nf_ct_l4proto_find()` as the default protocol object. Under `CONFIG_NF_CONNTRACK_TIMEOUT`, exposes `CTA_TIMEOUT_GENERIC_*` translation helpers.
- Risks/study notes: there is no packet-state machine here; generic tracking behavior is mostly “existence + timeout”. Worth reading as the minimal shape of an `nf_conntrack_l4proto`.

## `sources/bpf-next/net/netfilter/nf_conntrack_proto_gre.c`
- Purpose: GRE conntrack support, especially PPTP-style keyed GRE, with keymap management and timeout handling.
- Important symbols/config: keymap helpers `gre_keymap_lookup()`, `nf_ct_gre_keymap_add()`, `nf_ct_gre_keymap_destroy()`, tuple parser `gre_pkt_to_tuple()`, packet handler `nf_conntrack_gre_packet()`, per-net init `nf_conntrack_gre_init_net()`.
- Dependencies/integration: depends on `struct nf_ct_pptp_master` to store per-master keymap pointers, uses an RCU list plus `keymap_lock`, and exposes `nf_conntrack_l4proto_gre` for the generic conntrack core.
- Risks/study notes: non-PPTP/unsupported GRE falls back to zeroed keys, behaving more like generic matching. Only GRE version 1 with `GRE_PROTO_PPP` is handled specially. Keymap lifetime spans RCU list removal plus `kfree_rcu`, so lookup/add/destroy ordering matters.

## `sources/bpf-next/net/netfilter/nf_conntrack_proto_icmp.c`
- Purpose: ICMPv4 tuple extraction, inversion, timeout refresh, and ICMP error-to-related-connection resolution.
- Important symbols/config: `icmp_pkt_to_tuple()`, `nf_conntrack_invert_icmp_tuple()`, `nf_conntrack_icmp_packet()`, `nf_conntrack_inet_error()`, `nf_conntrack_icmpv4_error()`, plus netlink/timeout adapters.
- Dependencies/integration: uses inner-packet tuple parsing (`nf_ct_get_tuplepr()`), tuple inversion, conntrack lookup, per-net timeout state, and invalid-packet logging. Registered as `nf_conntrack_l4proto_icmp`.
- Risks/study notes: only a small set of request types can create new ICMP conntracks. `nf_conntrack_inet_error()` explicitly validates outer destination against the found conntrack tuple to avoid bogus `RELATED` classification. Invalid/error paths typically return `-NF_ACCEPT`, letting callers distinguish “malformed” from accepted traffic.

## `sources/bpf-next/net/netfilter/nf_conntrack_proto_icmpv6.c`
- Purpose: ICMPv6 tuple extraction, inversion, timeout refresh, error handling, and special redirect/ND control-flow treatment.
- Important symbols/config: `icmpv6_pkt_to_tuple()`, `nf_conntrack_invert_icmpv6_tuple()`, `nf_conntrack_icmpv6_packet()`, `nf_conntrack_icmpv6_redirect()`, `nf_conntrack_icmpv6_error()`, and ICMPv6 netlink/timeout helpers.
- Dependencies/integration: uses IPv6 checksum helpers, IPv6 address/hop-limit validation, shared `nf_conntrack_inet_error()` logic, and per-net timeout storage through `nf_icmpv6_pernet()`.
- Risks/study notes: some ND/MLD message types are marked `IP_CT_UNTRACKED` instead of becoming normal conntracks. Redirect validation is strict: hop limit must be `255` and source must be link-local. Visible oddity worth verifying: the ICMPv6 l4proto uses ICMPv6-specific timeout handlers but sets `.nlattr_max = CTA_TIMEOUT_ICMP_MAX`.

## `sources/bpf-next/net/netfilter/nf_conntrack_proto_sctp.c`
- Purpose: full SCTP connection-state tracker with chunk-level validation, verification-tag handling, timeout management, and netlink export/import.
- Important symbols/config: state tables `sctp_conntracks`, chunk walker `for_each_sctp_chunk`, validators `do_basic_checks()` and `sctp_error()`, transition logic `sctp_new_state()`, main handler `nf_conntrack_sctp_packet()`, early-drop check `sctp_can_early_drop()`.
- Dependencies/integration: depends on SCTP chunk parsing, per-conn spinlock state, per-net timeout arrays, event cache notifications, and optional netlink/procfs support.
- Risks/study notes: comments list unresolved protocol coverage gaps, including reply-direction INIT handling and incomplete multihoming support. Heartbeat/vtag recovery logic is subtle and stateful. This is one of the denser protocol trackers; studying chunk ordering and vtag rules is more important than the timeout plumbing.

## `sources/bpf-next/net/netfilter/nf_conntrack_proto_tcp.c`
- Purpose: main TCP conntrack engine: state machine, window/sequence validation, option parsing, retransmit heuristics, timeout selection, and netlink serialization.
- Important symbols/config: state tables `tcp_conntracks`, helpers `tcp_options()`, `tcp_sack()`, `tcp_in_window()`, `tcp_new()`, `nf_conntrack_tcp_packet()`, `nf_conntrack_tcp_set_closing()`. Per-net knobs: `tcp_loose`, `tcp_be_liberal`, `tcp_ignore_invalid_rst`, `tcp_max_retrans`, plus timeout arrays.
- Dependencies/integration: tightly integrated with seq-adjust (`nf_ct_seq_offset()`), NATed sequence accounting, event cache, optional synproxy handling, and per-net sysctl-backed defaults. Exported as `nf_conntrack_l4proto_tcp`.
- Risks/study notes: the ignored/invalid/accept split is core to understanding behavior; some packets intentionally pass while only annotating state for later resynchronization. Midstream pickup with `tcp_loose=1` is explicitly supported. RFC5961 challenge-ACK handling, simultaneous open, and timeout shortening for suspect FIN/RST traffic are major study points.

## `sources/bpf-next/net/netfilter/nf_conntrack_proto_udp.c`
- Purpose: lightweight UDP conntrack with checksum/header validation, unreplied vs replied timeouts, and “stream-like” promotion after bidirectional activity.
- Important symbols/config: `udp_error()`, `nf_conntrack_udp_packet()`, timeout netlink conversion helpers, `nf_conntrack_udp_init_net()`, `nf_conntrack_l4proto_udp`.
- Dependencies/integration: uses per-net UDP timeout arrays and optional flow-table offload timeout state. Netlink tuple handling reuses generic port tuple serializers.
- Risks/study notes: a zero UDP checksum is accepted. “Assured” status is set only after reply traffic stays active beyond `2 * HZ`, so one-shot request/reply traffic does not immediately get long-lived treatment.

## `sources/bpf-next/net/netfilter/nf_conntrack_sane.c`
- Purpose: SANE helper that watches the scanner control channel for `SANE_NET_START` and creates an expected TCP connection to the returned data port.
- Important symbols/config: module `ports[]`, local wire structs `sane_request` and `sane_reply_net_start`, helper `help()`, expectation policy `sane_exp_policy`, helper array `sane[]`.
- Dependencies/integration: uses helper private state `struct nf_ct_sane_master`, TCP payload parsing via `skb_header_pointer()`, and standard expectation APIs. Registered for both IPv4 and IPv6 TCP listeners.
- Risks/study notes: logic only triggers once the control connection is established in both directions and only for exact-size request/reply frames. The helper treats malformed or unsuccessful replies as ignorable, but expectation allocation/addition failure can drop the packet.

## `sources/bpf-next/net/netfilter/nf_conntrack_seqadj.c`
- Purpose: sequence/ack/SACK adjustment support for TCP payload mangling, typically used by helpers/NAT that change byte counts in-flight.
- Important symbols/config: `nf_ct_seqadj_init()`, `nf_ct_seqadj_set()`, `nf_ct_tcp_seqadj_set()`, `nf_ct_seq_adjust()`, `nf_ct_seq_offset()`, plus internal SACK adjustors.
- Dependencies/integration: depends on conntrack seqadj extension presence (`nfct_seqadj()`), conntrack lock for correction state, TCP checksum replacement helpers, and writable skb linear data.
- Risks/study notes: `nf_ct_seqadj_set()` warns if callers forgot the extension setup. Adjustment is TCP-only and mutates both header sequence fields and SACK blocks. This file is the shared byte-count correction backend called from `nf_confirm()` and OVS helper paths.

## `sources/bpf-next/net/netfilter/nf_conntrack_sip.c`
- Purpose: large SIP/SDP conntrack helper that parses signalling, manages expectations for signalling and RTP/RTCP media, and optionally cooperates with NAT mangling hooks.
- Important symbols/config: module params `ports`, `sip_timeout`, `sip_direct_signalling`, `sip_direct_media`, `sip_external_media`; exported `nf_nat_sip_hooks`; parser/export helpers like `ct_sip_parse_request()`, `ct_sip_get_header()`, `ct_sip_parse_header_uri()`, `ct_sip_get_sdp_header()`. Runtime handlers include `process_*` request/response paths and `sip_help_udp()`/`sip_help_tcp()`.
- Dependencies/integration: depends heavily on conntrack expectations, helper private state `struct nf_ct_sip_master`, SDP parsing for media addresses/ports, route checks for external media, and NAT callbacks for address/port rewriting and TCP sequence adjustment.
- Risks/study notes: parser behavior is intentionally strict in many places and returns `NF_DROP` on several parse failures. TCP mode linearizes the skb and iterates SIP messages using `Content-Length`, then may call NAT seq-adjust hooks with the aggregate length delta. Media expectation policy is class-specific and influenced by the direct/external media module params.

## `sources/bpf-next/net/netfilter/nf_conntrack_snmp.c`
- Purpose: SNMP broadcast helper that keeps track of broadcast/reply behavior and lets NAT rewrite if needed.
- Important symbols/config: module param `timeout`, exported `nf_nat_snmp_hook`, `snmp_conntrack_help()`, single expectation policy `exp_policy`, helper definition for IPv4/UDP port 161.
- Dependencies/integration: built around `nf_conntrack_broadcast_help()` plus an optional NAT callback. Registered as helper `"snmp"`.
- Risks/study notes: scope is narrow: IPv4-only, UDP/161-only, single expected flow. Most interesting behavior is delegated to broadcast helper and NAT hook, not implemented here.

## `sources/bpf-next/net/netfilter/nf_conntrack_standalone.c`
- Purpose: standalone conntrack module shell: per-net init/exit, procfs dumpers, stats views, sysctl registration, and optional automatic hook enablement.
- Important symbols/config: module param `enable_hooks`; proc helpers `print_tuple()`, `ct_seq_*`, `ct_cpu_seq_*`; `nf_conntrack_count()`. Sysctl tables expose global and per-net controls for table size, logging, accounting, timestamps, and per-protocol timeouts/knobs.
- Dependencies/integration: ties together conntrack core, per-protocol per-net state, procfs, sysctl, and pernet subsystem registration. `enable_hooks` triggers `nf_ct_netns_get(net, NFPROTO_INET)` during per-net init.
- Risks/study notes: proc iteration walks live hash buckets under RCU and may kill GC-eligible entries while dumping. Non-`init_net` namespaces get read-only access to global sysctls such as max/buckets. This file is the operational surface area for userspace observability and tuning.

## `sources/bpf-next/net/netfilter/nf_conntrack_tftp.c`
- Purpose: TFTP helper that creates an expected related UDP flow when it sees RRQ/WRQ control messages.
- Important symbols/config: module `ports[]`, exported `nf_nat_tftp_hook`, `tftp_help()`, expectation policy `tftp_exp_policy`, helper array `tftp[]`.
- Dependencies/integration: parses only the TFTP opcode after the UDP header, then uses expectation APIs or NAT callback setup. Registered for both IPv4 and IPv6 UDP helpers.
- Risks/study notes: only RRQ/WRQ install expectations; DATA/ACK/ERROR are logged only. Payload validation is minimal beyond opcode extraction, so semantics mostly rely on standard TFTP flow shape.

## `sources/bpf-next/net/netfilter/nf_conntrack_timeout.c`
- Purpose: conntrack timeout-policy attachment and detachment glue for named timeout objects managed by an external timeout subsystem.
- Important symbols/config: exported hook pointer `nf_ct_timeout_hook`, `nf_ct_untimeout()`, `nf_ct_set_timeout()`, `nf_ct_destroy_timeout()`.
- Dependencies/integration: requires a provider behind `nf_ct_timeout_hook` to resolve names and drop references. Uses conntrack timeout extension storage and cleanup iteration across a netns.
- Risks/study notes: `nf_ct_set_timeout()` hard-checks both L3 and L4 protocol match before attaching a policy. If the timeout hook base is absent, calls fail with `-ENOENT`. `nf_ct_untimeout()` only clears attached timeout pointers; it does not destroy conntracks.

## `sources/bpf-next/net/netfilter/nf_conntrack_timestamp.c`
- Purpose: seeds per-net conntrack timestamping default from a module parameter.
- Important symbols/config: module parameter `tstamp` backed by `nf_ct_tstamp`, and `nf_conntrack_tstamp_pernet_init()`.
- Dependencies/integration: writes `net->ct.sysctl_tstamp`; actual timestamp extension use/allocation is elsewhere.
- Risks/study notes: this is configuration-only glue. The important thing to study is how this default interacts with the standalone sysctl path, not the code here.

## `sources/bpf-next/net/netfilter/nf_dup_netdev.c`
- Purpose: packet forward/duplicate support for netdevice hooks and nftables offload, including actual egress transmit and flow-rule offload encoding.
- Important symbols/config: `nf_do_netdev_egress()`, `nf_fwd_netdev_egress()`, `nf_dup_netdev_egress()`, `nft_fwd_dup_netdev_offload()`.
- Dependencies/integration: depends on nftables packet context, device lookups, recursion tracking via `nf_get_nf_dup_skb_recursion()`, and flow action construction for hardware offload.
- Risks/study notes: ingress duplication may need to restore the MAC header with `skb_push()`. Missing devices free or drop the skb depending on move vs clone semantics. Offload path takes a device reference that `nft_flow_rule_destroy()` later releases.

## `sources/bpf-next/net/netfilter/nf_flow_table_bpf.c`
- Purpose: exposes an unstable BPF/XDP kfunc for looking up conntrack flow-table entries from XDP programs.
- Important symbols/config: `struct bpf_flowtable_opts { s32 error; }`, `bpf_xdp_flow_lookup()`, internal `bpf_xdp_flow_tuple_lookup()`, BTF kfunc registration set `nf_ft_kfunc_set`, and `nf_flow_register_bpf()`.
- Dependencies/integration: uses `nf_flowtable_by_dev()`, `flow_offload_lookup()`, `flow_offload_refresh()`, BTF kfunc registration for `BPF_PROG_TYPE_XDP`, and XDP/BPF fib lookup tuple layout.
- Risks/study notes: interface is explicitly marked unstable. Callers must pass `opts_len == 4`; failures are reported by returning `NULL` and storing `-errno` in `opts->error`. The helper computes an L2 `proto` value but the lookup path shown does not use it, so device plus flow tuple appear to be the real key inputs.
