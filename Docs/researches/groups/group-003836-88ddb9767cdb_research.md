## `sources/bpf-next/include/net/mac802154.h`
Purpose: public mac802154 driver/core interface for IEEE 802.15.4 radios. Key symbols are `ieee802154_hw`, `ieee802154_ops`, hardware capability/filter enums, skb header/PAN parsing helpers, endian conversion helpers, and lifecycle/RX/TX completion APIs (`ieee802154_alloc_hw`, `register_hw`, `rx_irqsafe`, `xmit_complete`). Dependencies are Linux skb/unaligned helpers plus 802.15.4 UAPI/core headers; integration role is the contract between low-level radio drivers and the mac802154 stack. Risks/study notes: inline skb parsing depends on a valid MAC header and enough bytes; invalid address modes only warn and return `NULL`, so callers must handle `NULL`/false results carefully; `xmit_sync` is explicitly deprecated.

## `sources/bpf-next/include/net/macsec.h`
Purpose: core MACsec data model and hardware-offload API surface. Important symbols include protocol constants (`MACSEC_TCI_*`, PN/SCI sizes), key/PN/salt types, SecY/SC/SA/stat structs, `macsec_context`, and `macsec_ops` callbacks for device/MAC/PHY offload management and stats retrieval. Dependencies include crypto AEAD, VLAN helpers, PHY/netdev types, and MACsec UAPI headers; integration role is shared state between software MACsec and accelerated drivers/PHYs. Risks/study notes: many fields are RCU/per-CPU/refcount protected, so correctness depends on external synchronization; `macsec_send_sci()` encodes subtle policy based on RX SC count and TX SC flags; offload code must respect whether `netdev` vs `phydev` is valid from `offload`.

## `sources/bpf-next/include/net/mana/gdma.h`
Purpose: primary hardware protocol and queue/memory abstraction header for Microsoft MANA/GDMA. Important content includes GDMA request/queue/event enums, device/resource/queue/context structs, doorbell/CQE/EQE/WQE HW layouts, DMA/MR/PD protocol messages, capability flags, and queue/memory/request function prototypes. Dependencies are DMA, netdevice, PCI, workqueues, debugfs, xarray, and shared-memory bootstrap support; integration role is the transport/control plane used by MANA Ethernet/RDMA drivers to communicate with NIC firmware and manage queues. Risks/study notes: many structs are marked “HW DATA”, so field layout/bitfields are ABI-sensitive; several names/fields appear typo-prone (`doolbell_id`, `destory_pd`), so matching firmware protocol matters more than aesthetics; queue index semantics differ by queue type and owner bits are central to empty/full detection.

## `sources/bpf-next/include/net/mana/hw_channel.h`
Purpose: defines the higher-level hardware communication channel layered on GDMA queues. Key symbols are bootstrap/init constants, HWC RX/TX OOB layouts, `hwc_work_request`, DMA buffer partitioning, CQ/WQ/channel context structs, and request send/create/destroy prototypes. Dependencies are `gdma.h` queue/WQE types plus completions, semaphores, and resource maps; integration role is synchronous/asynchronous control messaging during device bootstrap and runtime management. Risks/study notes: the in-flight request pool is indexed via `gdma_resource`; request/response max sizes are hard-limited to `0x1000`; RX/TX event handlers are callback-based, so lifetime of contexts and DMA buffers is critical.

## `sources/bpf-next/include/net/mana/mana.h`
Purpose: top-level MANA Ethernet driver contract and NIC command schema. Important symbols include queue/stat structs (`mana_txq`, `mana_rxq`, `mana_cq`, `mana_port_context`, `mana_context`), TX/RX OOB/CQE formats, queue sizing constants, RSS/hash definitions, ethtool stat containers, command enums, and request/response structs for vport, queue object, stats, and link configuration. Dependencies are XDP, net shaper, GDMA/HWC headers, ethtool/netdev/BPF/page-pool types; integration role is the shared definition layer for probe, queue provisioning, datapath, XDP, RSS, and hardware-stat interactions. Risks/study notes: many queue members are variable-length or counted arrays, so allocation size must match negotiated queue counts; TX/RX formats are ABI-facing “HW DATA”; several behaviors are feature-gated by capabilities such as short-form TX and coalescing.

## `sources/bpf-next/include/net/mana/mana_auxiliary.h`
Purpose: minimal wrapper for exposing MANA devices on the auxiliary bus. Key symbol is `struct mana_adev`, which embeds `struct auxiliary_device` and a `struct gdma_dev *`. Dependencies are `mana.h` and `<linux/auxiliary_bus.h>`; integration role is lightweight plumbing for subdevice-style registration. Risks/study notes: no include guard is present in this snippet, so safe inclusion depends on surrounding build discipline or prior transitive guards.

## `sources/bpf-next/include/net/mana/shm_channel.h`
Purpose: shared-memory bootstrap channel interface for MANA/GDMA VF setup/teardown. Important symbols are aperture sizing macros, `struct shm_channel`, and the `mana_smc_*` init/setup/teardown prototypes. Dependencies are device/MMIO types; integration role is very early hardware bootstrap before the regular HWC path is fully established. Risks/study notes: constants imply a tiny fixed register aperture (256 bits), so protocol packing is constrained and likely firmware-defined.

## `sources/bpf-next/include/net/mctp.h`
Purpose: internal MCTP transport, socket, routing, neighbor, and flow definitions. Important symbols include `mctp_hdr` and bit macros, address helper inlines, `mctp_sock`, `mctp_sk_key` with detailed locking/lifetime comments, skb control block helpers, route/dst structs, neighbor structs, and route/device API prototypes. Dependencies span skbuff, sockets, net namespaces, and MCTP UAPI/device headers; integration role is the core contract between MCTP sockets, routing, device bindings, and reassembly/tag tracking. Risks/study notes: this file carries substantial concurrency rules around `mctp_sk_key` refs vs `keys_lock`; `mctp_cb()` relies on a magic marker for debugging; route objects are RCU-managed and must not outlive grace periods.

## `sources/bpf-next/include/net/mctpdevice.h`
Purpose: MCTP network-device registration and per-device state. Key symbols are `struct mctp_dev`, `struct mctp_netdev_ops`, and registration/refcount/key-lifecycle APIs. Dependencies are netdevice, refcount, list, and the MCTP physical-binding enum; integration role is the device-facing half of the MCTP stack, letting link drivers participate in flow tracking and address ownership. Risks/study notes: address arrays are only modified under RTNL and read under `addrs_lock`; device refs are explicit and must pair `mctp_dev_hold/put`.

## `sources/bpf-next/include/net/mip6.h`
Purpose: minimal Mobile IPv6 mobility-header definition header. Important symbols are packed `struct ip6_mh` and mobility message type constants (`IP6_MH_TYPE_*`). Dependencies are skb and socket headers but the visible content is protocol-format only; integration role is shared parsing/identification of IPv6 mobility headers. Risks/study notes: the struct is packed and uses a flexible array for type-specific payload, so callers must bounds-check externally.

## `sources/bpf-next/include/net/mld.h`
Purpose: protocol structure and helper definitions for IPv6 Multicast Listener Discovery v1/v2. Important symbols are `mld_msg`, `mld2_grec`, `mld2_report`, `mld2_query`, response-code/QQIC floating-point decode macros, queue sizing constants, and `mldv2_mrc()` helper. Dependencies are IPv6 and ICMPv6 headers; integration role is low-level wire-format support for MLD control handling. Risks/study notes: the bitfield layout in `mld2_query` is endianness-sensitive; `mldv2_mrc()` implements RFC3810 encoded timing rules and is a likely place to verify against spec edge cases.

## `sources/bpf-next/include/net/mpls.h`
Purpose: tiny MPLS wire-format helper header. Key symbols are `MPLS_HLEN`, `struct mpls_shim_hdr`, `eth_p_mpls()`, `mpls_hdr()`, and `mpls_entry_encode()`. Dependencies are Ethernet/MPLS UAPI and skb helpers; integration role is packet parsing/encoding glue for MPLS-aware code. Risks/study notes: `mpls_entry_encode()` assumes caller provides already-valid label/TTL/TC values and does no range checking.

## `sources/bpf-next/include/net/mpls_iptunnel.h`
Purpose: lightweight MPLS lwtunnel encapsulation metadata definition. Important symbols are `struct mpls_iptunnel_encap` and `mpls_lwtunnel_encap()`. Dependencies are `lwtunnel_state`; integration role is interpreting `lwtstate->data` as an MPLS label stack/TTL policy block. Risks/study notes: the payload is variable-length (`label[]`), so allocation and bounds are entirely external.

## `sources/bpf-next/include/net/mptcp.h`
Purpose: main public/internal definitions for Multipath TCP option state, schedulers, path managers, and skb extensions. Important symbols include `mptcp_ext`, `mptcp_out_options`, scheduler/PM ops structs, config-dependent helpers (`sk_is_mptcp`, option builders/parsers), skb extension move/copy/collapse helpers, IPv6 hooks, and BPF accessor. Dependencies are TCP/skbuff/types plus config guards; integration role is the interface layer between generic TCP code, MPTCP core, schedulers, PM implementations, and optional BPF. Risks/study notes: behavior changes heavily under `CONFIG_MPTCP`; the skb-extension helpers assume specific ownership/freeze semantics; reset-option access relies on skb ext presence rather than header parsing.

## `sources/bpf-next/include/net/mrp.h`
Purpose: protocol and state-machine definitions for Multiple Registration Protocol. Important symbols are PDU/message/vector-attribute headers, applicant/event/action enums, `mrp_attr`, application/applicant/port structs, skb CB accessor, and join/leave/init APIs. Dependencies are netdevice, skb, RB trees, timers, and packet_type; integration role is generic MRP framework used by specific applications such as MVRP. Risks/study notes: applicant state is timer- and queue-driven with explicit locking; `mrp_cb()` overlays `skb->cb`, so coexistence with other users depends on protocol ownership of the skb.

## `sources/bpf-next/include/net/ncsi.h`
Purpose: small external API for NCSI-managed netdevices. Important symbols are externally visible device states, `struct ncsi_dev`, and config-gated VLAN/register/start/stop/unregister APIs with stubs when disabled. Dependencies are `net_device` and kernel config; integration role is a thin control interface for NIC sideband management. Risks/study notes: most detail is intentionally hidden in internal headers; callers must handle disabled-config stubs returning `-EINVAL`, `-ENOTTY`, or `NULL`.

## `sources/bpf-next/include/net/ndisc.h`
Purpose: IPv6 Neighbor Discovery protocol definitions plus extensible device-specific hooks. Important symbols include ICMP type/option constants, ND message structs, `ndisc_options`, `ndisc_ops`, numerous inline wrappers around device hooks, address-option sizing/parsing helpers, neighbor lookup helpers, and send/receive/update APIs. Dependencies are IPv6, ICMPv6, neighbor tables, netdevice, hash helpers, and optional 6LoWPAN support; integration role is the core ND contract between IPv6 stack, neighbor cache, and link-layer specific option handling. Risks/study notes: `ndisc_ops` callbacks allow per-device override of parsing/address generation, so behavior may vary significantly by link type; redirect vs non-redirect option paths are intentionally distinct; many helpers are `CONFIG_IPV6` gated.

## `sources/bpf-next/include/net/neighbour.h`
Purpose: generic neighbor cache framework used by ARP, ND, and related subsystems. Important symbols include NUD state masks, tunable indices (`NEIGH_VAR_*`), `neigh_parms`, `neigh_statistics`, `neighbour`, `neigh_ops`, proxy-neighbor structures, hash/table definitions, lookup/update/output helpers, refcount helpers, and proc/sysctl interfaces. Dependencies are heavy: netdevice, skbuff, RCU, workqueues, sysctl, rtnetlink, and tracker support; integration role is the reusable L2/L3 neighbor resolution engine for multiple protocols. Risks/study notes: correctness depends on a mix of RCU, locks, seqcount, timers, and refcounts; fast-path helpers like `neigh_output()` may bypass full resolution if cached HH data is valid; table/hash APIs are central and easy to misuse if lifetime rules are ignored.

## `sources/bpf-next/include/net/neighbour_tables.h`
Purpose: shared numeric identifiers for neighbor tables. Important symbols are `NEIGH_ARP_TABLE`, `NEIGH_ND_TABLE`, `NEIGH_NR_TABLES`, and pseudo-table `NEIGH_LINK_TABLE`. Dependencies/integration are minimal: this is an index contract used by neighbor-table infrastructure. Study note: no behavior here, just stable enum values.

## `sources/bpf-next/include/net/net_debug.h`
Purpose: common netdevice/netif logging helpers and debug macros. Important symbols are printk-style function declarations, once-only wrappers, `netdev_dbg`/`netif_dbg` variants with dynamic-debug and `DEBUG` gating, and `DEBUG_NET_WARN_*` config-aware assertions. Dependencies are `struct net_device`, bug/kern-level headers, and dynamic debug support; integration role is consistent logging API for drivers and networking core. Risks/study notes: many debug macros compile to dead code when disabled, so side effects in arguments would be dangerous; `*_once` state uses static `.data..once` storage.

## `sources/bpf-next/include/net/net_failover.h`
Purpose: failover netdevice state and feature-mask definitions. Key symbols are `struct net_failover_info`, create/destroy prototypes, and VLAN/encapsulation feature masks. Dependencies include `<net/failover.h>` and netdevice stats types; integration role is tracking primary/standby devices and aggregated stats for failover interfaces. Risks/study notes: stats aggregation is protected by a spinlock, implying readers/writers outside this header must coordinate.

## `sources/bpf-next/include/net/net_namespace.h`
Purpose: master definition of `struct net` and network-namespace lifecycle APIs. Important symbols are the very large `struct net` with per-subsystem embedded namespace state, namespace refcount/tracker helpers, iteration macros, pernet registration APIs, sysctl helpers, route-genid bumpers, `possible_net_t`, and config-dependent reference semantics. Dependencies are extensive across nearly every networking subsystem and namespace support; integration role is foundational infrastructure every network stack component depends on. Risks/study notes: many members are config-conditional, so offsets/layout vary across builds; reference tracking has separate refcounted vs non-refcounted trackers; pernet init/exit rules are explicitly subtle and concurrency-sensitive.

## `sources/bpf-next/include/net/net_ratelimit.h`
Purpose: declaration of the networking global ratelimit state. Key symbol is `extern struct ratelimit_state net_ratelimit_state`; integration role is shared rate-limited logging throttle. Study note: behavior lives elsewhere; this header is just the exported handle.

## `sources/bpf-next/include/net/net_shaper.h`
Purpose: generic NIC hardware traffic-shaper object model and ops. Important symbols are binding/handle/shaper structs, `enum net_shaper_binding_type`, and `net_shaper_ops` callbacks for grouping, set/delete, and capability queries. Dependencies are UAPI net_shaper definitions plus netdevice/devlink/netlink extack types; integration role is the abstraction through which devices expose queue/node shaping to the networking core. Risks/study notes: “zeroed means unset” is part of the API contract; scope/parent/leaf semantics are external and drivers must enforce capability constraints.

## `sources/bpf-next/include/net/net_trackers.h`
Purpose: config-dependent typedefs for netdevice and netns reference trackers. Key symbols are `netdevice_tracker` and `netns_tracker`, either real `ref_tracker *` or empty structs. Integration role is lightweight portability glue used by objects that optionally participate in refcount debugging. Study note: code using these types must tolerate them being zero-sized placeholders.

## `sources/bpf-next/include/net/netdev_lock.h`
Purpose: helpers defining when/how per-netdevice instance locks vs RTNL should be used. Important symbols are try/assert helpers, `netdev_need_ops_lock()`, lock/unlock wrappers for ops/full/compat modes, lockdep comparison/class setup, and `netdev_lock_dereference()`. Dependencies include lockdep, netdevice, rtnetlink, and optionally net shaper; integration role is lock policy normalization for modern netdev ops and queue-management paths. Risks/study notes: semantics depend on `request_ops_lock`, `queue_mgmt_ops`, and possibly `net_shaper_ops`; lock ordering between multiple devices is only allowed under RTNL per `netdev_lock_cmp_fn()`.

## `sources/bpf-next/include/net/netdev_netlink.h`
Purpose: tiny container for netdev-netlink binding state. Key symbol is `struct netdev_nl_sock` with a mutex and binding list. Integration role is internal bookkeeping for netdev netlink sockets. Study note: no APIs here, just shared structure layout.

## `sources/bpf-next/include/net/netdev_queues.h`
Purpose: queue configuration/statistics and lockless TX stop/wake helper API for netdevices. Important symbols include queue config/stat structs, `netdev_stat_ops`, `netdev_queue_mgmt_ops`, queue-config/getters, queue leasing capability checks, and the `netif_txq_*` / `netif_subqueue_*` macros implementing producer-consumer barrier rules. Dependencies are netdevice, netlink extack, DMA device access, and BQL; integration role is both control-plane (queue management/stats) and datapath (safe stop/wake patterns). Risks/study notes: the stop/wake macros assume single-producer/single-consumer concurrency and up-to-date descriptor availability expressions; misuse outside documented contexts can leave queues improperly scheduled.

## `sources/bpf-next/include/net/netdev_rx_queue.h`
Purpose: definition of per-RX-queue objects and lease/restart helpers. Important symbols are `struct netdev_rx_queue`, sysfs attribute wrapper `rx_queue_attribute`, queue index helpers, lease-direction enum, and lease/restart APIs. Dependencies include XDP, page-pool, RPS, sysfs/kobject, queue config, and tracker types; integration role is the runtime object the stack uses to attach NAPI/XDP/RPS/pool state to each RX queue. Risks/study notes: comments distinguish fields protected by the netdev ops lock; leased queues maintain cross-pointers between physical and virtual devices, so lifetime tracking is important.

## `sources/bpf-next/include/net/netevent.h`
Purpose: generic network event notifier API. Important symbols are `struct netevent_redirect`, `enum netevent_notif_type`, and register/unregister/call notifier prototypes. Dependencies are notifier chains plus `dst_entry`/`neighbour`; integration role is a cross-subsystem event bus for neighbor updates, redirects, multipath hash changes, etc. Study note: event payload type depends entirely on the enum value.

## `sources/bpf-next/include/net/netfilter/br_netfilter.h`
Purpose: bridge/netfilter glue for skb bridge metadata, encapsulation handling, and IPv6 bridge prerouting. Important symbols are `nf_bridge_alloc()`, `nf_bridge_update_protocol()`, hook/protocol helpers, encapsulation push helper, `bridge_parent_rtable()`, and config-gated IPv6 validation/prerouting helpers. Dependencies include netfilter, bridge private internals, skb extensions, and optional IPv6 support; integration role is the bridge-specific adapter layer for netfilter processing. Risks/study notes: it includes a bridge private header via relative path, indicating tight coupling; many helpers compile to stubs or `NULL` when bridge netfilter/IPv6 support is absent.

## `sources/bpf-next/include/net/netfilter/ipv4/nf_conntrack_ipv4.h`
Purpose: exports IPv4 conntrack L4 protocol handlers. Important symbols are extern `nf_conntrack_l4proto_*` instances for TCP/UDP/ICMP and optional SCTP/GRE. Integration role is registration/lookup linkage for conntrack core. Study note: this is declaration-only; feature availability follows config flags.

## `sources/bpf-next/include/net/netfilter/ipv4/nf_defrag_ipv4.h`
Purpose: IPv4 netfilter defragmentation control API. Key symbols are `nf_defrag_ipv4_enable()` and `_disable()`. Integration role is enabling namespace-scoped fragment reassembly for conntrack/NAT/filtering users. Study note: minimal interface, behavior elsewhere.

## `sources/bpf-next/include/net/netfilter/ipv4/nf_dup_ipv4.h`
Purpose: IPv4 packet duplication helper declaration for netfilter actions. Key symbol is `nf_dup_ipv4()`, parameterized by netns, skb, hook, gateway, and output ifindex. Integration role is underlying helper for dup/fwd style actions in IPv4 hooks. Study note: duplication semantics are not visible here.

## `sources/bpf-next/include/net/netfilter/ipv4/nf_reject.h`
Purpose: IPv4 reject/unreach/TCP reset helper declarations. Important symbols are `nf_send_unreach`, `nf_send_reset`, and skb-building helpers for v4 ICMP unreachable and TCP reset responses. Dependencies are IP, ICMP, skb, and generic `nf_reject.h`; integration role is common backend for reject targets/actions. Risks/study notes: hook number and ingress device are part of the API, reflecting routing/context sensitivity.

## `sources/bpf-next/include/net/netfilter/ipv6/nf_conntrack_ipv6.h`
Purpose: exports the IPv6-specific ICMPv6 conntrack L4 protocol descriptor. Key symbol is `extern const struct nf_conntrack_l4proto nf_conntrack_l4proto_icmpv6`. Integration role is declaration glue for conntrack core.

## `sources/bpf-next/include/net/netfilter/ipv6/nf_defrag_ipv6.h`
Purpose: IPv6 defragmentation and fragment-cache interface for netfilter/conntrack. Important symbols are enable/disable/init/cleanup/gather prototypes and `struct nft_ct_frag6_pernet` holding sysctl/fqdir state. Dependencies include skb/types/sysctl/fqdir internals; integration role is the IPv6 fragment-reassembly service used by conntrack and nftables CT features. Risks/study notes: this is namespace-scoped stateful machinery; gather/init lifecycle must be paired correctly.

## `sources/bpf-next/include/net/netfilter/ipv6/nf_dup_ipv6.h`
Purpose: IPv6 packet duplication helper declaration. Key symbol is `nf_dup_ipv6()`. Integration role mirrors the IPv4 dup helper for IPv6 hooks.

## `sources/bpf-next/include/net/netfilter/ipv6/nf_reject.h`
Purpose: IPv6 reject/reset helper declarations. Important symbols are `nf_send_unreach6`, `nf_send_reset6`, and skb constructors for v6 TCP reset and ICMPv6 unreachable replies. Dependencies include ICMPv6 and generic reject helpers; integration role is shared support for IPv6 reject actions.

## `sources/bpf-next/include/net/netfilter/nf_bpf_link.h`
Purpose: BPF-to-netfilter link attach interface. Important symbols are `struct bpf_nf_ctx` and config-gated `bpf_nf_link_attach()` with an `-EOPNOTSUPP` stub when unavailable. Dependencies are BPF attrs/progs and nf hook state; integration role is the attach point for netfilter BPF links. Study note: the runtime context exposed to BPF is just `state` plus `skb`.

## `sources/bpf-next/include/net/netfilter/nf_conntrack.h`
Purpose: central public/internal definition header for netfilter connection tracking objects and helpers. Important symbols include per-protocol private unions, per-net conntrack state, `struct nf_conn`, tuple/zone/net helpers, lookup/get/put/refresh/kill/allocation APIs, timeout checks, hash-table accessors, and per-net ID accessors. Dependencies are deep across netns, tuple/L4proto headers, NAT/options/config guards; integration role is the backbone shared by conntrack core, helpers, NAT, BPF, and ancillary features. Risks/study notes: refcount ownership via skb `_nfct` is subtle and documented inline; many fields are config-conditional; expiration logic depends on confirmed/dying ordering and memory barriers.

## `sources/bpf-next/include/net/netfilter/nf_conntrack_acct.h`
Purpose: accounting extension definitions for conntrack entries. Important symbols are `nf_conn_counter`, `nf_conn_acct`, lookup/add/update helpers, config-gated enablement tests, and per-net init. Dependencies are netns, conntrack core, and extension framework; integration role is optional per-direction packet/byte accounting stored as an extension. Risks/study notes: extension creation is suppressed by per-net `sysctl_acct`; callers must accept `NULL` even when accounting code is compiled in.

## `sources/bpf-next/include/net/netfilter/nf_conntrack_act_ct.h`
Purpose: conntrack extension used by TC `act_ct` to record interface indices. Important symbols are `struct nf_conn_act_ct_ext`, lookup/add/fill helpers, and `CONFIG_NET_ACT_CT` stubs. Dependencies are conntrack core/common/extension headers; integration role is metadata propagation from skb/device into conntrack for TC action use. Study note: filling only occurs in `init_net`, which is a visible policy choice in this header.

## `sources/bpf-next/include/net/netfilter/nf_conntrack_bpf.h`
Purpose: registration hooks for exposing conntrack/NAT objects to BPF/BTF when supported. Important symbols are wrapper struct `nf_conn___init` and config-gated `register_*_bpf()` / cleanup stubs. Dependencies are kconfig, conntrack core, debug-info/BTF build settings; integration role is build-time feature plumbing rather than datapath logic. Study note: availability depends on both feature being built and BTF info generation.

## `sources/bpf-next/include/net/netfilter/nf_conntrack_bridge.h`
Purpose: bridge-specific conntrack hook registration contract. Important symbols are `struct nf_ct_bridge_info` and register/unregister APIs. Dependencies are module/types/Ethernet and `nf_hook_ops`; integration role is letting bridge-aware conntrack code publish a set of hook ops as a unit. Study note: no SPDX line here beyond plain guard style; otherwise very small surface.

## `sources/bpf-next/include/net/netfilter/nf_conntrack_core.h`
Purpose: declarations for conntrack core processing and lifecycle shared by standalone and compatibility users. Important symbols are `nf_conntrack_in`, net init/cleanup functions, tuple inversion/find/confirm APIs, lock globals, timeout/status mutators, and `nf_conntrack_confirm()` inline wrapper that also flushes cached events. Dependencies include netfilter, conntrack core/ecache/L4proto headers; integration role is the operational center around which packet tracking, hash insertion, and event delivery revolve. Risks/study notes: confirm path may replace `skb_nfct`; lock usage is explicit with shared lock arrays and expectation lock assertions.

## `sources/bpf-next/include/net/netfilter/nf_conntrack_count.h`
Purpose: per-key connection counting support for limits/matches. Important symbols are `nf_conncount_list`, opaque `nf_conncount_data`, and APIs for init/destroy/count/add/gc/cache free. Dependencies are skbuff, tuple, zone, spinlocks, and lists; integration role is a side data structure layered over conntrack for counting active matching flows. Study note: each list tracks its own last-GC timestamps/counts, hinting at localized garbage collection.

## `sources/bpf-next/include/net/netfilter/nf_conntrack_ecache.h`
Purpose: event-cache extension and notifier API for conntrack/expectation events. Important symbols are `struct nf_conntrack_ecache`, event item/notifier structs, config-gated register/unregister/deliver/report helpers, event-cache setters, and per-net ecache lifecycle APIs. Dependencies are conntrack, expectations, netns, extensions, and optional timestamps; integration role is deferred/coalesced event delivery to listeners such as ctnetlink. Risks/study notes: almost everything is `CONFIG_NF_CONNTRACK_EVENTS` dependent; cached timestamp semantics intentionally record first cached event, not last.

## `sources/bpf-next/include/net/netfilter/nf_conntrack_expect.h`
Purpose: definitions and APIs for conntrack expectations (anticipated related flows). Important symbols are `struct nf_conntrack_expect`, expectation-policy constants, lookup/unlink/remove/iterate/allocation/init/related-report APIs, and zone helpers. Dependencies are refcounting, timers, conntrack core/zones, and optional NAT state; integration role is the mechanism helpers use to admit related connections such as data channels. Risks/study notes: expectations are network-namespace scoped and RCU/finalizer managed; `NF_CT_EXP_F_SKIP_MASTER` changes matching semantics and is easy to overlook.

## `sources/bpf-next/include/net/netfilter/nf_conntrack_extend.h`
Purpose: generic extension framework for attaching optional state to `struct nf_conn`. Important symbols are `enum nf_ct_ext_id`, `struct nf_ct_ext`, existence/find/add helpers, and extension generation ID management. Dependencies are slab allocation and conntrack core; integration role is the common storage mechanism behind helper/NAT/accounting/timestamp/timeout/etc extensions. Risks/study notes: extension IDs are config-conditional, so enumeration layout varies by build; `gen_id` invalidation means some ext pointers can become unusable until confirmation.

## `sources/bpf-next/include/net/netfilter/nf_conntrack_helper.h`
Purpose: conntrack helper registration and helper-extension definitions. Important symbols are helper flags/name constants, `struct nf_conntrack_helper`, `struct nf_conn_help`, registration/lookup/assign/invoke APIs, NAT-helper registry, and helper-expectfn infrastructure. Dependencies are conntrack core/extend/expect plus modules/refcounting; integration role is the programmable layer that understands higher-level protocols and establishes expectations/NAT interactions. Risks/study notes: helper-private data is fixed at 32 bytes and compile-time checked; user-space helpers and NAT helper modules are both represented here, so lifetime and module refs matter.

## `sources/bpf-next/include/net/netfilter/nf_conntrack_l4proto.h`
Purpose: abstract interface for per-L4-protocol conntrack implementations. Important symbols are `struct nf_conntrack_l4proto`, protocol-specific tuple/error/packet handlers, per-net init helpers, lookup `nf_ct_l4proto_find()`, netlink tuple helpers, invalid-packet logging helpers, and some convenience per-net accessors. Dependencies are netlink, conntrack core, and protocol-specific per-net state types; integration role is the plugin contract used by conntrack core for TCP/UDP/ICMP/SCTP/GRE/etc. Risks/study notes: the struct mixes packet processing, netlink serialization, timeout objects, and procfs printing; some helpers are only valid after protocol checks, e.g. TCP-specific state accessors.

## `sources/bpf-next/include/net/netfilter/nf_conntrack_labels.h`
Purpose: conntrack label extension definitions and helpers. Important symbols are `NF_CT_LABELS_MAX_SIZE`, `struct nf_conn_labels`, lookup/add helpers, replacement API, and get/put usage accounting. Dependencies are conntrack core/extend, netns, UAPI connlabel limits; integration role is optional bitset tagging of conntrack entries for policy/matching. Risks/study notes: this header intentionally avoids `nf_ct_ext_find()` in one helper because flow dissector cannot depend on conntrack symbols; allocation is gated by `labels_used`.

## `sources/bpf-next/include/net/netfilter/nf_conntrack_seqadj.h`
Purpose: sequence-number adjustment extension for TCP payload mangling/NAT-like cases. Important symbols are `struct nf_ct_seqadj`, `struct nf_conn_seqadj`, lookup/add helpers, init/set/update APIs, and offset query helper. Dependencies are conntrack extensions and conntrack direction enums; integration role is storing and applying per-direction TCP sequence deltas. Study note: all adjustment state is per direction and keyed by correction position.

## `sources/bpf-next/include/net/netfilter/nf_conntrack_synproxy.h`
Purpose: SYNPROXY-specific conntrack extension definitions. Important symbols are `struct nf_conn_synproxy`, lookup/add helpers, and `nf_ct_add_synproxy()` which also ensures seqadj state is present. Dependencies are seqadj, netns generic, and conntrack extensions; integration role is small feature glue for tracking proxy-generated initial sequence/timestamp offsets. Risks/study notes: the helper silently no-ops when SYNPROXY is not enabled; when enabled it couples SYNPROXY and seqadj extensions.

## `sources/bpf-next/include/net/netfilter/nf_conntrack_timeout.h`
Purpose: timeout-object support for assigning named protocol timeout policies to conntracks. Important symbols are `struct nf_ct_timeout`, `struct nf_conn_timeout`, lookup/add/data helpers, `nf_ct_set_timeout()`, `nf_ct_destroy_timeout()`, and optional hook table `nf_ct_timeout_hooks`. Dependencies are netns, conntrack core/common/extend, refcounting, and L4proto descriptors; integration role is per-flow override of protocol timeout tables, typically from netlink/userspace policy. Risks/study notes: timeout data is opaque variable-length payload owned by the L4 proto; most functionality is stubbed out unless `CONFIG_NF_CONNTRACK_TIMEOUT`.

## `sources/bpf-next/include/net/netfilter/nf_conntrack_timestamp.h`
Purpose: timestamp extension definitions for conntrack entries. Important symbols are `struct nf_conn_tstamp`, lookup/add helpers, and per-net init hook. Dependencies are netns, conntrack core/common/extend; integration role is optional start/stop time recording for flows. Risks/study notes: extension creation is gated by per-net `sysctl_tstamp`, so callers cannot assume timestamps exist even when compiled in.

## `sources/bpf-next/include/net/netfilter/nf_conntrack_tuple.h`
Purpose: canonical conntrack tuple representation and comparison helpers. Important symbols are `struct nf_conntrack_man`, `struct nf_conntrack_tuple`, mask structs, debug dump helpers, direction macro, tuple-hash entry, and equality/masked-compare helpers. Dependencies are netfilter tuple-common types and list-nulls; integration role is the key identity format for hash lookup, NAT manipulation, expectations, and netlink serialization. Risks/study notes: the tuple deliberately separates manipulable source and fixed destination portions for NAT; masked comparison only masks source fields and always requires exact destination match.

## `sources/bpf-next/include/net/netfilter/nf_conntrack_zones.h`
Purpose: inline helpers for conntrack zone selection and comparison. Important symbols are `nf_ct_zone()`, init/template/add helpers, directional zone checks, and equality helpers against flows/expectations. Dependencies are zones common definitions and conntrack core; integration role is keeping multi-tenant conntrack partitioning logic lightweight in call sites. Study note: when zones are disabled, all helpers collapse to the default zone semantics.

## `sources/bpf-next/include/net/netfilter/nf_dup_netdev.h`
Purpose: nftables/netdev duplicate-forward helper declarations and recursion control. Important symbols are `nf_dup_netdev_egress()`, `nf_fwd_netdev_egress()`, `NF_RECURSION_LIMIT`, `nf_get_nf_dup_skb_recursion()`, and offload helper declaration. Dependencies include nftables packet info, netdevice, scheduler/current, and per-CPU softnet data; integration role is egress duplication/forwarding actions for netdev family rules plus offload plumbing. Risks/study notes: recursion tracking differs between RT and non-RT builds, which matters for reentrancy protection.
