## `sources/bpf-next/include/net/flow.h`
- Purpose: core flow-description types for routing/output lookup, shared across IPv4/IPv6/tunnel paths.
- Important symbols: `struct flowi_common` carries common selectors (`oif/iif`, mark, `dscp_t`, proto, flags, security ID, UID, multipath hash, tunnel key); `struct flowi4`/`flowi6` add address and L4-union fields; `FLOWI_FLAG_*` encode relaxed source-port/source-address and known-next-hop behavior.
- Dependencies/integration: depends on `inet_dscp.h` to strip ECN when storing DSCP; `flowi4_init_output()` hardwires `flowi4_iif = LOOPBACK_IFINDEX`, showing output lookups are modeled as locally originated traffic.
- Risks/study notes: many field aliases are macros over embedded structs, so layout is ABI-like and easy to misuse if refactored; note the explicit address grouping comments and long-word alignment attributes, which matter for hashing/copies.

## `sources/bpf-next/include/net/flow_dissector.h`
- Purpose: shared packet-dissection schema for extracting match/hash keys from skbs for TC, hashing, BPF flow dissectors, and classifier offload.
- Important symbols: `enum flow_dissector_key_id` enumerates all supported extracted key types; `struct flow_dissector` stores a `used_keys` bitset plus per-key offsets into a target object; `struct flow_keys` is the common compact key layout used for hashing/digests.
- Dependencies/integration: tied to userspace-visible flower flags via `TCA_FLOWER_KEY_FLAGS_*`; supports BPF via `struct bpf_flow_dissector` and `flow_dissector_bpf_prog_attach_check()` under `CONFIG_BPF_SYSCALL`.
- Risks/study notes: offsets and key presence are data-driven, so callers must check `dissector_uses_key()` before casting targets; MPLS/tunnel options have fixed-size caps, which bound feature support and memory layout.

## `sources/bpf-next/include/net/flow_offload.h`
- Purpose: TC/driver offload contract for match extraction, action representation, stats, and flow-block callback plumbing.
- Important symbols: typed `flow_match_*` wrappers expose key/mask pairs; `enum flow_action_id` and `struct flow_action_entry` define the offload action ABI; `struct flow_rule` packages a dissector-based match plus variable-length action list.
- Dependencies/integration: builds directly on `flow_dissector.h`; uses netlink extack heavily for driver capability rejection; flow-block types (`flow_block_cb`, `flow_block_offload`) connect qdiscs/devices to `tc_setup` callbacks.
- Risks/study notes: `flow_action_entry` is a large tagged union with driver-owned destructor hooks and cookies, so lifetime bugs are a real risk; stats validation helpers enforce uniform HW-stats mode across multi-action rules, which drivers must honor.

## `sources/bpf-next/include/net/fou.h`
- Purpose: public interface for Foo-over-UDP and GUE encapsulation helpers.
- Important symbols: header-length helpers (`fou_encap_hlen()`, `gue_encap_hlen()`), builders (`__fou_build_header()`, `__gue_build_header()`), and `register_fou_bpf()`.
- Dependencies/integration: depends on tunnel metadata (`ip_tunnels.h`), GUE format (`gue.h`), UDP, skbs, and flow types; intended for tunnel transmit paths that prepend UDP-based encapsulation.
- Risks/study notes: only prototypes are visible here; the split between FOU and GUE suggests shared caller paths with encapsulation-specific header builders.

## `sources/bpf-next/include/net/fq.h`
- Purpose: generic fair-queuing state containers used by networking subsystems implementing DRR-style per-flow scheduling.
- Important symbols: `struct fq_flow` stores one queue plus backlog/deficit; `struct fq_tin` groups flows into a logical class with `new_flows`/`old_flows`; `struct fq` owns global flow table, bitmap, limits, and accounting.
- Dependencies/integration: pure infrastructure header; behavior is supplied via callback typedefs for dequeue, free, and filter operations.
- Risks/study notes: collision handling is explicit through `default_flow`; memory and packet limits are tracked separately, so callers need to understand both drop triggers.

## `sources/bpf-next/include/net/fq_impl.h`
- Purpose: inline implementation of the generic fair-queuing engine declared in `fq.h`.
- Important symbols: enqueue/dequeue/drop/reset helpers (`fq_tin_enqueue()`, `fq_tin_dequeue()`, `fq_flow_drop()`, `fq_reset()`), classifier/hash selection (`fq_flow_idx()`, `fq_flow_classify()`), and “fattest flow” eviction.
- Dependencies/integration: assumes caller holds `fq->lock` for most operations; allocates flow table via `kvzalloc_objs()` and bitmap helpers.
- Risks/study notes: starvation avoidance and DRR behavior are encoded in list moves between `new_flows` and `old_flows`; memory overlimit handling drops from the fattest flow, not necessarily the newest offender, which affects QoS behavior.

## `sources/bpf-next/include/net/garp.h`
- Purpose: Generic Attribute Registration Protocol declarations for bridge/STP-adjacent registration applications like GVRP.
- Important symbols: wire-format headers (`garp_pdu_hdr`, `garp_msg_hdr`, `garp_attr_hdr`), applicant state/event/action enums, and runtime objects (`garp_application`, `garp_applicant`, `garp_port`).
- Dependencies/integration: tied to `stp_proto`, `net_device`, timers, skb queues, and RCU; applications register themselves via `garp_register_application()`.
- Risks/study notes: skb control-block reuse via `garp_cb()` depends on `BUILD_BUG_ON` size safety; per-port applicant pointers are RCU-managed, so teardown ordering matters.

## `sources/bpf-next/include/net/gen_stats.h`
- Purpose: generic queueing/netlink statistics export helpers for traffic-control code.
- Important symbols: `struct gnet_stats_basic_sync` is the synchronized byte/packet counter primitive; `struct gnet_dump` carries netlink serialization context; estimator lifecycle helpers are declared via `gen_*_estimator`.
- Dependencies/integration: depends on rtnetlink/pkt_sched/gen_stats UAPI types and `u64_stats_sync`; intended for qdisc/class/action stats reporting paths.
- Risks/study notes: the header explicitly distinguishes stack-local unsynchronized stats from shared stats requiring helper APIs; callers must match copy/add/update paths correctly to avoid torn reads.

## `sources/bpf-next/include/net/genetlink.h`
- Purpose: core Generic Netlink family/operation API exposed to kernel subsystems.
- Important symbols: `struct genl_family`, `genl_ops`, `genl_small_ops`, `genl_split_ops`, and `genl_info`; helpers cover message construction, parsing, multicast/unicast, notifications, and family registration.
- Dependencies/integration: layered over netlink core and net namespaces; supports family-level and per-op attribute policies plus per-socket private storage.
- Risks/study notes: family layout contains public and “private: internal use only” fields, so external users should initialize only documented members; `split_ops` requires exactly one of DO/DUMP capability paths, which is easy to misconfigure.

## `sources/bpf-next/include/net/geneve.h`
- Purpose: Geneve tunnel wire-format definitions and lightweight device helpers.
- Important symbols: `struct geneve_opt`, `struct genevehdr`, `GENEVE_UDP_PORT`, `GENEVE_CRIT_OPT_TYPE`, and `netif_is_geneve()`.
- Dependencies/integration: depends on UDP tunnel infrastructure and `net_device` link-ops string matching; optional fallback-device creation is available under `CONFIG_INET`.
- Risks/study notes: bitfield layout is endian-sensitive; option/header flexible arrays imply callers must compute lengths from `opt_len` carefully.

## `sources/bpf-next/include/net/gre.h`
- Purpose: GRE wire-format definitions plus helper APIs for GRE protocol registration, parsing, and header construction.
- Important symbols: `gre_base_hdr`, `gre_full_hdr`, `gre_protocol`, `gre_calc_hlen()`, `gre_flags_to_tnl_flags()`, `gre_tnl_flags_to_gre_flags()`, and `gre_build_header()`.
- Dependencies/integration: bridges GRE flags with generic IP tunnel flag bitmaps; interacts with GSO/checksum state when building headers.
- Risks/study notes: `gre_build_header()` conditionally writes checksum/key/seq fields from the tail backward, so caller-provided `hdr_len` must exactly match selected flags; `netif_is_gretap()`/`netif_is_ip6gretap()` rely on string kinds.

## `sources/bpf-next/include/net/gro.h`
- Purpose: central Generic Receive Offload state and helper logic for protocol GRO implementations.
- Important symbols: `struct napi_gro_cb` stores per-skb GRO state; helpers cover recursion limiting, header access/pull, checksum validation/conversion, remote-checksum adjustment, flush decisions, and batch delivery.
- Dependencies/integration: tightly coupled to `sk_buff`, NAPI `gro_node`, IPv4/IPv6 checksum helpers, and indirect-call GRO protocol entry points.
- Risks/study notes: this is highly stateful code using `skb->cb`; checksum correctness depends on `csum_valid`, `csum_cnt`, and `gro_remcsum_start` invariants; recursion is capped at `GRO_RECURSION_LIMIT` and forces flush on overflow.

## `sources/bpf-next/include/net/gro_cells.h`
- Purpose: per-CPU GRO cell abstraction for devices needing deferred/serialized GRO handoff.
- Important symbols: `struct gro_cells` holding per-CPU `gro_cell` storage and the lifecycle/receive API.
- Dependencies/integration: depends on `net_device`, `sk_buff`, and percpu allocation; implementation is elsewhere.
- Risks/study notes: header is intentionally thin; study together with implementation to understand queueing and teardown guarantees.

## `sources/bpf-next/include/net/gso.h`
- Purpose: shared Generic Segmentation Offload helpers and per-skb GSO control-block layout.
- Important symbols: `struct skb_gso_cb`, `SKB_GSO_CB()`, tunnel-header/headroom helpers, checksum reset/make helpers, and segmentation entry points like `skb_gso_segment()`.
- Dependencies/integration: uses the upper half of `skb->cb` (`SKB_GSO_CB_OFFSET 32`), so coexistence with other control-block users is layout-sensitive.
- Risks/study notes: `gso_pskb_expand_head()` adjusts stored `mac_offset` after reallocation; checksum helpers are aware of remote-checksum offload and must not be bypassed casually.

## `sources/bpf-next/include/net/gtp.h`
- Purpose: GTP protocol constants, wire-format structs, and simple device-kind helper.
- Important symbols: control/data port constants, message type constants, `gtp0_header`, `gtp1_header`, `gtp1_header_long`, `gtp_ie`, `gtp_pdu_session_info`, and `netif_is_gtp()`.
- Dependencies/integration: depends on rtnetlink link-kind dispatch and standard netdevice/types headers.
- Risks/study notes: packed wire structs mirror spec layouts directly; optional flags (`GTP1_F_*`) are exposed but parsing/building logic is not in this header.

## `sources/bpf-next/include/net/gue.h`
- Purpose: Generic UDP Encapsulation wire-format and option-validation helpers.
- Important symbols: `struct guehdr`, standard/private flag constants, option-length calculators, and `validate_gue_flags()`.
- Dependencies/integration: endian-specific bitfield layout from `<asm/byteorder.h>`; intended to be consumed by FOU/GUE encapsulation and receive code.
- Risks/study notes: `guehdr_priv_flags_len()` currently returns zero, so private option handling is intentionally minimal; validation treats unknown standard or private bits as fatal.

## `sources/bpf-next/include/net/handshake.h`
- Purpose: generic netlink-backed TLS handshake service API for kernel consumers.
- Important symbols: `struct tls_handshake_args`, completion callback `tls_done_func_t`, client/server hello entry points for anonymous/x509/PSK modes, and cancel/close helpers.
- Dependencies/integration: depends on `struct socket`/`struct sock`, keyrings/certs via `key_serial_t`, and ancillary-message helpers for TLS alerts/record types.
- Risks/study notes: API is asynchronous via `ta_done`; fixed-size `ta_my_peerids[5]` is a visible capacity constraint.

## `sources/bpf-next/include/net/hotdata.h`
- Purpose: “read mostly” global networking fast-path data grouped into a single hot structure.
- Important symbols: `struct net_hotdata` aggregates common packet offload/protocol objects, skb caches, RPS knobs, per-CPU defer nodes, and frequently read sysctl-like tuning values.
- Dependencies/integration: conditionally embeds IPv4/IPv6 protocol/offload objects and RPS data; several legacy secret macros alias into this singleton.
- Risks/study notes: field order and cacheline intent matter for performance; exposing mutable tuning and protocol objects from one global increases coupling across fast paths.

## `sources/bpf-next/include/net/hwbm.h`
- Purpose: hardware buffer manager pool interface.
- Important symbols: `struct hwbm_pool` with size/accounting, per-buffer constructor, mutex, and private data; `hwbm_buf_free()`, `hwbm_pool_refill()`, `hwbm_pool_add()`.
- Dependencies/integration: behavior is compiled out behind `CONFIG_HWBM`, replaced by no-op stubs.
- Risks/study notes: call sites must tolerate `-EOPNOTSUPP`-style behavior implicitly via zero-return stubs when the feature is disabled.

## `sources/bpf-next/include/net/icmp.h`
- Purpose: IPv4 ICMP interface and stats helpers.
- Important symbols: `struct icmp_err`, global error conversion table, SNMP stat macros, send helpers (`__icmp_send`, `icmp_send`, `icmp_ndo_send`), receive/error/init APIs, and `icmp_build_probe()`.
- Dependencies/integration: uses `inet_skb_parm`/`IPCB` metadata from IPv4 receive paths; NAT changes `icmp_ndo_send()` behavior behind `CONFIG_NF_NAT`.
- Risks/study notes: the non-NAT `icmp_ndo_send()` stub synthesizes a zeroed `inet_skb_parm`, so callers must not assume richer context there.

## `sources/bpf-next/include/net/ieee80211_radiotap.h`
- Purpose: comprehensive radiotap header, field, and TLV definitions for 802.11 monitor metadata.
- Important symbols: `struct ieee80211_radiotap_header`, large enums for presence bits and per-field flags, typed payload structs for VHT/HE/EHT/TLV/vendor formats, and `ieee80211_get_radiotap_len()`.
- Dependencies/integration: relies on packed layout, unaligned little-endian access, and `__struct_group`; this is effectively a protocol ABI header.
- Risks/study notes: extremely layout-sensitive; new presence bits and TLV payloads make parsing versionless and bitmap-driven, so consumers must honor alignment/length rules rather than assume fixed order.

## `sources/bpf-next/include/net/ieee802154_netdev.h`
- Purpose: interface layer between IEEE 802.15.4 devices and the rest of the kernel, covering frame formats, header encode/decode, MLME, and link-layer security hooks.
- Important symbols: many packed MAC frame structs; `ieee802154_hdr_*` push/pull/peek helpers; address conversion helpers; skb control block `ieee802154_mac_cb`; `ieee802154_llsec_ops` and `ieee802154_mlme_ops`.
- Dependencies/integration: depends on 802.15.4 socket/address/config headers and `net_device->ml_priv` for MLME ops.
- Risks/study notes: heavy endian-specific bitfields and variable header composition mean correctness is serialization-sensitive; multiple helpers temporarily pull/push skb data, so callers must preserve skb state carefully.

## `sources/bpf-next/include/net/ieee8021q.h`
- Purpose: small helper API for mapping DSCP and queue counts into IEEE 802.1Q traffic-type priorities.
- Important symbols: `enum ieee8021q_traffic_type`, `SIMPLE_IETF_DSCP_TO_IEEE8021Q_TT()`, and optional helpers `ietf_dscp_to_ieee8021q_tt()` / `ieee8021q_tt_to_tc()`.
- Dependencies/integration: implementation is feature-gated by `CONFIG_NET_IEEE8021Q_HELPERS`.
- Risks/study notes: disabled-config stubs return `-EOPNOTSUPP`, so callers need fallback behavior; BE/BK ordering is noted as spec-nonintuitive.

## `sources/bpf-next/include/net/if_inet6.h`
- Purpose: core IPv6 per-interface, address, multicast, and anycast runtime structure definitions.
- Important symbols: `struct inet6_ifaddr`, `ifmcaddr6`, `ifacaddr6`, `inet6_dev`, multicast socket/source-filter lists, and mapping helpers like `ipv6_eth_mc_map()`.
- Dependencies/integration: tightly coupled to IPv6 addrconf, MLD, neighbor parameters, SNMP stats, timers/workqueues, and `net_device`.
- Risks/study notes: many objects are refcounted and RCU-protected simultaneously; `inet6_dev` is large and synchronization-heavy, so understanding which list/lock protects which field is essential.

## `sources/bpf-next/include/net/ife.h`
- Purpose: metadata encode/decode API for IFE (in-band flow export) packets.
- Important symbols: `ife_encode()`, `ife_decode()`, TLV encode/decode/iteration helpers.
- Dependencies/integration: feature-gated by `CONFIG_NET_IFE`; disabled builds get NULL/zero stubs.
- Risks/study notes: callers must tolerate feature-off stubs; TLV helpers operate on raw buffer pointers, so bounds checking belongs in implementation/callers.

## `sources/bpf-next/include/net/inet6_connection_sock.h`
- Purpose: IPv6-specific helpers for connection-oriented INET sockets.
- Important symbols: route helpers for socket/request paths and `inet6_csk_xmit()`.
- Dependencies/integration: sits on top of generic `inet_connection_sock` logic, `flowi6`, request sockets, and dst entries.
- Risks/study notes: this header is only an API seam; behavior lives elsewhere and should be studied alongside IPv6 TCP/transport routing code.

## `sources/bpf-next/include/net/inet6_hashtables.h`
- Purpose: IPv6 socket hash-table lookup helpers paralleling the IPv4 `inet_hashtables` logic.
- Important symbols: IPv6 ehash function types, established/listener/reuseport lookup declarations, `__inet6_lookup()`, `inet6_steal_sock()`, `__inet6_lookup_skb()`, and `inet6_match()`.
- Dependencies/integration: only present when `CONFIG_IPV6` is enabled; depends on IPv6 address hashing, reuseport logic, and skb fast-path socket stealing.
- Risks/study notes: fast path distinguishes refcounted established hits from unrefcounted listener/reuseport selections; address/device matching semantics mirror IPv4 but with full `in6_addr` comparisons.

## `sources/bpf-next/include/net/inet_common.h`
- Purpose: shared IPv4/IPv6 socket operation declarations and a few common GRO/GSO helpers.
- Important symbols: exported `proto_ops` objects, generic connect/bind/listen/send/recv/ioctl helpers, control-socket create/destroy, and `indirect_call_gro_receive`.
- Dependencies/integration: broad glue layer between protocol families and generic socket code.
- Risks/study notes: several functions take `struct sockaddr_unsized *`, reflecting newer size-aware socket-address handling; the indirect GRO wrapper shares the recursion/flush semantics from `gro.h`.

## `sources/bpf-next/include/net/inet_connection_sock.h`
- Purpose: main infrastructure for connection-oriented INET sockets, especially TCP-like protocols.
- Important symbols: `struct inet_connection_sock_af_ops`, `struct inet_connection_sock`, timer constants/state, accept-queue helpers, timer manipulation helpers, PMTU and ping-pong ACK helpers.
- Dependencies/integration: extends `inet_sock`; embeds request-sock queues, retrans/delack/keepalive timers, congestion-control/ULP hooks, and AF-specific callbacks.
- Risks/study notes: several timer fields are manipulated locklessly with acquire/release semantics; the large `icsk_ca_priv` fixed buffer is effectively an in-struct plugin ABI for congestion control.

## `sources/bpf-next/include/net/inet_dscp.h`
- Purpose: strict DSCP-only helper type and conversions that intentionally exclude ECN bits.
- Important symbols: `dscp_t`, `INET_DSCP_MASK`, `INET_DSCP_LEGACY_TOS_MASK`, `inet_dsfield_to_dscp()`, `inet_dscp_to_dsfield()`, and `inet_validate_dscp()`.
- Dependencies/integration: used by flow/routing/socket code to separate policy-routing/classification DSCP handling from ECN state.
- Risks/study notes: the design prevents accidental ECN inclusion in comparisons/hashes; callers storing raw TOS/traffic-class values need explicit conversion.

## `sources/bpf-next/include/net/inet_ecn.h`
- Purpose: ECN encode/decode/manipulation helpers for IPv4, IPv6, sockets, and tunnel encapsulation/decapsulation.
- Important symbols: ECN constants, socket transmit helpers, IPv4/IPv6 CE/ECT1 mutators, `INET_ECN_encapsulate()`, decapsulation logic, and skb DS-field access.
- Dependencies/integration: interacts with IP/IPv6 headers, checksum adjustment, socket TOS/tclass fields, VLAN-protocol dispatch, and tunnel RFC behavior.
- Risks/study notes: decapsulation distinguishes “log-worthy broken”, “drop”, and “success” outcomes; IPv6 header ECN changes must compensate `CHECKSUM_COMPLETE`, unlike IPv4.

## `sources/bpf-next/include/net/inet_frag.h`
- Purpose: generic fragment-queue infrastructure shared by IPv4/IPv6 reassembly users.
- Important symbols: `struct fqdir`, `inet_frag_queue`, `inet_frags`, fragment flags, v4/v6 compare keys, memory-accounting helpers, reassembly APIs, and `ip_frag_ecn_table`.
- Dependencies/integration: uses rhashtable, rbtrees, timers, refcounts, per-net directories, and skb drop reasons.
- Risks/study notes: fragmentation state mixes hash-table lifetime, RCU destruction, per-queue locks, and global memory thresholds; ECN aggregation across fragments is explicit and protocol-neutral.

## `sources/bpf-next/include/net/inet_hashtables.h`
- Purpose: core IPv4 socket hash-table/bind-bucket infrastructure and fast-path lookup helpers.
- Important symbols: bind bucket types (`inet_bind_bucket`, `inet_bind2_bucket`), listen/established hash buckets, `inet_hashinfo`, bind hash functions, lookup helpers, reuseport helpers, and address/port cookie macros.
- Dependencies/integration: central to TCP/UDP demux, bind conflict checking, connect port allocation, and TIME_WAIT handling; interoperates with IPv6 through v4-mapped fields when enabled.
- Risks/study notes: “fastreuse”/“fastreuseport” flags are performance-critical cached predicates; the code relies on packed adjacent fields like `sk_portpair`/`sk_addrpair` for fast comparisons, making layout assumptions important.

## `sources/bpf-next/include/net/inet_sock.h`
- Purpose: base IPv4/INET socket state, request-socket extension, corking state, and many small policy helpers.
- Important symbols: `struct ip_options`, `ip_options_rcu`, `inet_request_sock`, `inet_sock`, cork structs, inet flag bit definitions/macros, DSCP accessors, address-binding helpers, and request-mark/bound-device logic.
- Dependencies/integration: extends `struct sock`; integrates IPv6 sidecar state when enabled, IP options, multicast membership, and flow-based corking.
- Risks/study notes: `inet_sock` field aliases map directly into `sock_common`, so external code depends on layout; `sk_to_full_sk()` special-cases SYN-RECV/TIME-WAIT, which is easy to overlook in generic socket consumers.

## `sources/bpf-next/include/net/inet_timewait_sock.h`
- Purpose: compact TIME_WAIT socket representation and lifecycle API.
- Important symbols: `struct inet_timewait_sock`, bind/unhash/schedule/purge helpers, and network accessor helpers.
- Dependencies/integration: reuses `sock_common` layout, bind bucket pointers, death-row scheduling, timers, and optional PSP / xmit validation hooks.
- Risks/study notes: this is explicitly a memory-optimized substitute for full sockets; many fields mirror `inet_sock`/`sock_common`, so consistency with lookup code is critical.

## `sources/bpf-next/include/net/inetpeer.h`
- Purpose: peer cache for persistent per-destination metrics and ICMP rate-limiting state.
- Important symbols: `struct inetpeer_addr`, `inet_peer`, `inet_peer_base`, address setters/getters for v4/v6, lookup/put helpers, rate-limit helper, and tree invalidation.
- Dependencies/integration: uses rbtrees, seqlocks, refcounts, RCU, IPv6 address types, and route metric arrays.
- Risks/study notes: the key is a family-tagged union compared wordwise; `rid` shares storage with `rcu_head`, so users must respect the “queued for deletion” comment.

## `sources/bpf-next/include/net/ioam6.h`
- Purpose: IPv6 IOAM namespace/schema runtime objects and service API.
- Important symbols: `struct ioam6_namespace`, `ioam6_schema`, `ioam6_pernet_data`, lookup/fill helpers, trace-node-length computation, init/exit, tunnel init/exit, and event emission.
- Dependencies/integration: per-net storage hangs off `net->ipv6.ioam6_data`; uses rhashtable, RCU, and IOAM UAPI/genl headers.
- Risks/study notes: namespaces and schemas reference each other via RCU pointers; visible API suggests dynamic schema registration plus packet trace insertion.

## `sources/bpf-next/include/net/ip.h`
- Purpose: central IPv4 stack header exposing skb metadata, send/receive/fragmentation helpers, socket-cookie state, stats macros, RA chain hooks, and many inline policy routines.
- Important symbols: `struct inet_skb_parm`/`IPCB`, `struct ipcm_cookie`, fragmentation iter/state helpers, transmit helpers (`ip_append_data`, `ip_make_skb`, `ip_queue_xmit`), PMTU/DF/ID logic, multicast-address mapping helpers, and many socket/sysctl helpers.
- Dependencies/integration: pulls together `inet_sock`, routing, flow/flow_dissector, netns hashing, lwtunnel, SNMP, and IPv4 option handling.
- Risks/study notes: this is a major integration header with many ABI-like inline rules; pay attention to DSCP-vs-ECN separation (`ip4h_dscp()`), PMTU policy helpers, and fragment-user namespaces, since subtle policy bugs tend to originate here.

## `sources/bpf-next/include/net/ip6_checksum.h`
- Purpose: IPv6 pseudo-header and transport checksum helpers.
- Important symbols: `csum_ipv6_magic()`, `ip6_compute_pseudo()`, TCP/UDP checksum builders (`tcp_v6_check`, `__tcp_v6_send_check`, `tcp_v6_gso_csum_prep`, `udp_v6_check`, `udp6_set_csum`).
- Dependencies/integration: layered on IPv6 and skb transport-header conventions; used in normal transmit and GSO preparation.
- Risks/study notes: GSO prep zeroes `payload_len` and seeds TCP checksum for later segmentation; callers must distinguish pseudo-header seed setup from final checksum completion.
