## `sources/bpf-next/include/net/tcp_ecn.h`

- Purpose: inline TCP ECN/AccECN policy and packet-state helpers for SYN negotiation, feedback validation, CE/ECT accounting, and AccECN option handling.
- Important symbols/configuration: `enum tcp_ecn_mode` encodes inbound/outbound policy combinations; `enum tcp_accecn_option` controls post-negotiation option emission; many helpers gate behavior on `tcp_ecn_mode_rfc3168()`, `tcp_ecn_mode_accecn()`, `tcp_ecn_mode_pending()`, and sysctls like `sysctl_tcp_ecn`, `sysctl_tcp_ecn_fallback`, `sysctl_tcp_ecn_option_beacon`.
- Dependencies: tightly coupled to `struct tcp_sock`, `struct sock`, `TCP_SKB_CB`, `inet_csk()->icsk_ack.pending`, IP ECN constants from `inet_ecn.h`, congestion-control hooks such as `tcp_ca_needs_ecn()` / `tcp_ca_needs_accecn()` / `tcp_ca_ect_1_negotiation()`, and TCP header ACE/CWR/ECE bits.
- Integration role: called during SYN/SYNACK send/receive, third-ACK validation, per-packet receive accounting, and AccECN option parsing; it bridges wire-level ECN semantics into TCP control-plane fields like `ecn_flags`, `received_ce`, `received_ecn_bytes`, `accecn_opt_demand`.
- Risks/study notes: many helpers assume exact ECN numeric encodings (`BUILD_BUG_ON` guards some of this); counter updates mix 24-bit wire counters with 32-bit state and sign extension, so wraparound logic matters; behavior is config/runtime-policy sensitive and fallback can silently downgrade to RFC3168 or no ECN; several helpers mutate ACK urgency, so packet sequencing context is important.

## `sources/bpf-next/include/net/tcp_states.h`

- Purpose: canonical numeric TCP socket state definitions and bitmask forms for filtering/querying states.
- Important symbols/configuration: integer state enum (`TCP_ESTABLISHED` through `TCP_BOUND_INACTIVE`), `TCP_MAX_STATES`, `TCP_STATE_MASK`, `TCP_ACTION_FIN`, and per-state bitmasks `TCPF_*`.
- Dependencies: shared by TCP core, diag/proc tooling, and any code storing/querying `sk_state`.
- Integration role: gives stable ABI-like constants for state machines and user-visible reporting paths.
- Risks/study notes: enum ordering is semantically significant because masks use `1 << state`; adding/reordering states would ripple into filters and exported state values.

## `sources/bpf-next/include/net/tcx.h`

- Purpose: TCX support layer for attaching BPF multi-program bundles to netdevice ingress/egress and coordinating mini-qdisc state.
- Important symbols/configuration: `struct tcx_entry` owns `miniq`, `bpf_mprog_bundle`, `miniq_active`, RCU head; `struct tcx_link` wraps `bpf_link`; most functionality exists only under `CONFIG_NET_XGRESS`, syscall-facing attach/query only under `CONFIG_BPF_SYSCALL`.
- Dependencies: `linux/bpf_mprog.h`, `net_device` `tcx_ingress/tcx_egress` pointers, RTNL, RCU, queue accounting helpers `net_inc_ingress_queue()` / `net_inc_egress_queue()`.
- Integration role: provides fetch/create/update/free helpers for device TCX attachment points, action-code normalization (`tcx_action_code()`), and feature-disabled stubs returning `-EINVAL`.
- Risks/study notes: nearly every mutating helper requires RTNL; lifetime is RCU-managed and `tcx_entry_sync()` explicitly waits for swapped program entries to quiesce; config-off stubs can mask missing feature support unless callers check for `-EINVAL`.

## `sources/bpf-next/include/net/timewait_sock.h`

- Purpose: minimal common definition for protocol-specific time-wait socket slab allocation metadata.
- Important symbols/configuration: `struct timewait_sock_ops` carries slab pointer, slab name, and object size.
- Dependencies: generic socket layer and per-protocol timewait implementations allocate/finalize via these ops.
- Integration role: acts as a tiny interface contract rather than containing logic.
- Risks/study notes: correctness depends on external code matching `twsk_obj_size` with actual embedded struct layout; nothing here enforces consistency.

## `sources/bpf-next/include/net/tipc.h`

- Purpose: small TIPC header utility for receive-packet steering key selection.
- Important symbols/configuration: `KEEPALIVE_MSG_MASK`; `tipc_hdr_rps_key()` returns source-node identity for normal messages and randomizes keepalive probe keys.
- Dependencies: `tipc_basic_hdr` wire layout, host-endian conversion via `ntohl`, entropy from `get_random_bytes()`.
- Integration role: supports RPS/load distribution without pinning keepalive traffic to a single core.
- Risks/study notes: relies on exact header bit mask interpretation; keepalive detection is heuristic by masked `w[0]`, so format changes would alter steering behavior.

## `sources/bpf-next/include/net/tls.h`

- Purpose: core kTLS internal types/constants for software TX/RX, device offload, record tracking, and resynchronization.
- Important symbols/configuration: protocol constants (`TLS_MAX_PAYLOAD_SIZE`, header/AAD/IV/tag sizes), config enum (`TLS_BASE`, `TLS_SW`, `TLS_HW`, `TLS_HW_RECORD`), primary context structs `tls_context`, `tls_sw_context_{tx,rx}`, `tls_offload_context_{tx,rx}`, `tls_record_info`, `tlsdev_ops`, and flags in `enum tls_context_flags`.
- Dependencies: crypto AEAD API, socket/TCP internals (`icsk_ulp_data`), workqueues, scatterlists, `net_device`, `uapi/linux/tls.h`; optional device helpers are gated by `CONFIG_TLS_DEVICE`.
- Integration role: central internal ABI between kTLS core, software crypto path, strparser receive path, and NIC offload drivers; helper accessors (`tls_get_ctx()`, `tls_sw_ctx_rx()`, `tls_offload_ctx_tx()`, resync setters/checkers) are the glue.
- Risks/study notes: struct layout matters because drivers treat `driver_state[]` as in-place private storage and `tls_offload_context_rx` requires `sw` as first member; many fields are concurrency-sensitive (`refcount`, RCU netdev pointer, atomic resync flags); offload detection relies on function-pointer identity checks, which is subtle but deliberate.

## `sources/bpf-next/include/net/tls_prot.h`

- Purpose: pure TLS protocol constant definitions for record types and alert codes.
- Important symbols/configuration: `TLS_RECORD_TYPE_*`, `TLS_ALERT_LEVEL_*`, `TLS_ALERT_DESC_*`.
- Dependencies: consumer code can avoid hard-coded numeric protocol values.
- Integration role: internal shared vocabulary for protocol parsing/reporting paths.
- Risks/study notes: header is intentionally declarative; if IANA assignments evolve, consumers need synchronized updates here.

## `sources/bpf-next/include/net/tls_toe.h`

- Purpose: interface for registered inline TLS TOE devices handling listen-socket hashing/unhashing and device lifecycle.
- Important symbols/configuration: `struct tls_toe_device` with `feature`, `hash`, `unhash`, `release`, `kref`; helpers `tls_toe_{bypass,hash,unhash,register_device,unregister_device}`.
- Dependencies: generic `struct sock`, `kref`, linked-list registration.
- Integration role: abstracts optional TOE provider hooks from the rest of TLS networking code.
- Risks/study notes: API is pointer-heavy and optional by design; driver lifetime is reference-counted, so release semantics are external and critical.

## `sources/bpf-next/include/net/transp_v6.h`

- Purpose: IPv6 transport-layer declarations for protocol init/exit, ancillary data handling, and proc-style socket dumping.
- Important symbols/configuration: extern `proto` objects (`rawv6_prot`, `udpv6_prot`, `tcpv6_prot`, `pingv6_prot`), init/exit prototypes, `ip6_datagram_recv_*` / `ip6_datagram_send_ctl()`, `LOOPBACK4_IPV6`, `IPV6_SEQ_DGRAM_HEADER`.
- Dependencies: IPv6 flow/cookie types, `seq_file`, socket/skbuff infrastructure.
- Integration role: shared declaration hub for IPv6 transport modules and diagnostics.
- Risks/study notes: mostly declarations; any consumer assumes common control-message behavior is split among the `_common_ctl` and `_specific_ctl` helpers.

## `sources/bpf-next/include/net/tso.h`

- Purpose: generic TCP segmentation offload helpers plus newer DMA mapping helpers for GSO payloads.
- Important symbols/configuration: `struct tso_t` for header/data iteration, `TSO_HEADER_SIZE`, `tso_count_descs()`, builder/start prototypes; `struct tso_dma_map` and `struct tso_dma_map_completion_state` encapsulate IOVA-path vs fallback per-region mapping.
- Dependencies: `sk_buff`, DMA mapping/IOMMU APIs, frag metadata, IP header details.
- Integration role: used by drivers to walk GSO packets, build segment headers, and map/unmap payload DMA with a common abstraction that can exploit contiguous IOVA mappings.
- Risks/study notes: completion-time cleanup is split between generic `tso_dma_map_complete()` and driver fallback unmapping; callers must preserve `completion_state` accurately or leak mappings; the IOVA fast path is conditional and invisible unless the driver checks the boolean return.

## `sources/bpf-next/include/net/tun_proto.h`

- Purpose: defines compact one-byte tunnel next-protocol values and Ethernet protocol conversion helpers.
- Important symbols/configuration: `TUN_P_*` constants and bidirectional converters `tun_p_to_eth_p()` / `tun_p_from_eth_p()`.
- Dependencies: Ethernet protocol constants from `<linux/if_ether.h>`.
- Integration role: used by VXLAN-GPE/NSH-style encapsulations that carry compact protocol IDs instead of full Ethertypes.
- Risks/study notes: unmapped values return `0`, so callers must treat `0` as invalid/unknown and not as a valid protocol.

## `sources/bpf-next/include/net/udp.h`

- Purpose: major internal UDP header covering hash-table structures, checksum helpers, socket init, lookup APIs, segmentation helpers, stats macros, and many core declarations.
- Important symbols/configuration: `udp_skb_cb`, `udp_hslot` / `udp_hslot_main` / `udp_table`, config split for `CONFIG_BASE_SMALL` hash4 support, sysctl externs, checksum helpers, `udp_lib_init_sock()`, `udp_flow_src_port()`, receive scratch caching (`udp_dev_scratch`), stats macros, and receive segmentation helpers `udp_rcv_segment()` / `udp_post_segment_fix_csum()`.
- Dependencies: IPv4/IPv6 inet socket types, GSO/GRO, SNMP, seq/proc, poll, indirect call wrappers, per-CPU accounting, many UDPv4/v6 implementation files.
- Integration role: central internal ABI for UDP core and UDP-based tunnels; it defines how sockets are hashed, initialized, checksummed, segmented, and accounted across IPv4/IPv6.
- Risks/study notes: behavior changes materially with `CONFIG_BASE_SMALL` and `CONFIG_IPV6`; `udp_lib_hash()` intentionally `BUG()`s, forcing protocol-specific callers to use real implementations; checksum/segmentation helpers rely on precise SKB checksum states and loopback quirks; `udp_lib_init_sock()` allocates per-node producer queues and can fail early.

## `sources/bpf-next/include/net/udp_tunnel.h`

- Purpose: shared API for UDP-based tunnel sockets, transmit helpers, GRO/offload integration, and NIC UDP port offload bookkeeping.
- Important symbols/configuration: `struct udp_port_cfg`, `udp_sock_create{4,6}()`, `struct udp_tunnel_sock_cfg`, parsable tunnel types enum, `udp_tunnel_info`, transmit functions `udp_tunnel_xmit_skb()` / `udp_tunnel6_xmit_skb()`, partial-offload helpers, and large `udp_tunnel_nic_info` / `udp_tunnel_nic_ops` infrastructure.
- Dependencies: `udp.h`, `ip_tunnels.h`, optional IPv6, netdevice notifiers, rtnl, NIC feature flags like `NETIF_F_RX_UDP_TUNNEL_PORT`.
- Integration role: it is the contract between tunnel drivers, UDP core, and NIC drivers that want checksum/GRO/port-table offloads or port notifications.
- Risks/study notes: comments explicitly call UDP tunnel port notifications “best-effort”; many helpers are no-ops if `CONFIG_INET` / `CONFIG_NET_UDP_TUNNEL` are off; lock expectations vary (`ASSERT_RTNL`, custom NIC ops lock); partial GSO handling mutates `gso_type`, so ordering with other encapsulations matters.

## `sources/bpf-next/include/net/vsock_addr.h`

- Purpose: declarations for AF_VSOCK address initialization, validation, comparison, binding state, and generic sockaddr casting.
- Important symbols/configuration: `vsock_addr_init()`, `vsock_addr_validate()`, `vsock_addr_bound()`, `vsock_addr_unbind()`, `vsock_addr_equals_addr()`, `vsock_addr_cast()`.
- Dependencies: `struct sockaddr_vm` from UAPI and generic `sockaddr_unsized`.
- Integration role: consolidates address handling rules for the vsock subsystem.
- Risks/study notes: implementation is elsewhere; callers should expect strict validation/casting semantics because the transport uses non-IP addressing.

## `sources/bpf-next/include/net/vxlan.h`

- Purpose: internal VXLAN/VXLAN-GBP/VXLAN-GPE definitions, device/socket structures, flags, and helper routines for offload validation, VNI encoding, and control-plane integration.
- Important symbols/configuration: wire structs `vxlanhdr`, `vxlanhdr_gbp`, `vxlanhdr_gpe`; flags such as `VXLAN_HF_VNI`, `VXLAN_HF_GBP`, `VXLAN_HF_NP`; runtime structs `vxlan_sock`, `vxlan_rdst`, `vxlan_config`, `vxlan_dev`, VNI stats/group structs; many `VXLAN_F_*` feature flags and allowed/shareable flag masks.
- Dependencies: UDP tunnel infrastructure, metadata dst, switchdev, rtnetlink, nexthop, IPv4/IPv6 helpers, RCU, rhashtables, per-cpu stats.
- Integration role: defines both data-plane parsing/building helpers (`vxlan_hdr()`, `vxlan_vni()`, `vxlan_compute_rco()`, `vxlan_build_gbp_hdr()`) and control-plane object layout used by the VXLAN driver and offload/switchdev interactions.
- Risks/study notes: endianness-specific VNI helpers are easy to misuse; feature gating in `vxlan_features_check()` is strict and disables checksum/GSO offloads on malformed encapsulation layout; many socket-sharing rules depend on exact receive-path flag equality; GPE has a restricted allowed-flag set.

## `sources/bpf-next/include/net/wext.h`

- Purpose: wireless extensions compatibility declarations with config-dependent stubs.
- Important symbols/configuration: ioctl handlers under `CONFIG_WEXT_CORE`, proc hooks under `CONFIG_WEXT_PROC`, private ioctl helpers under `CONFIG_WEXT_PRIV`.
- Dependencies: `iw_handler.h`, net namespace, net_device wireless stats.
- Integration role: lets legacy wireless userspace interfaces compile even when feature subsets are disabled.
- Risks/study notes: disabled configurations return `-EINVAL` or `NULL` macros rather than missing symbols, so callers need runtime error handling rather than assuming support.

## `sources/bpf-next/include/net/x25.h`

- Purpose: comprehensive internal X.25 packet-layer header defining protocol constants, socket/neighbor/route structs, timers, state values, global lists, and subsystem function prototypes.
- Important symbols/configuration: packet type constants (`X25_CALL_REQUEST`, `X25_DATA`, etc.), state enums (`X25_STATE_*`, `X25_LINK_STATE_*`), default timers/window/packet size constants, facility constants, `struct x25_route`, `x25_neigh`, `x25_sock`, `x25_forward`, inline refcount helpers, and many subsystem entry points grouped by source file comments.
- Dependencies: generic sockets, timers, skbuff queues, netdevices, sysctl, global locking (`rwlock_t` lists).
- Integration role: internal umbrella header for the X.25 stack across AF_X25 sockets, LAPB link integration, routing/forwarding, facilities negotiation, timers, and proc/sysctl support.
- Risks/study notes: many globals and refcounted objects imply complex lifetime rules; state machine constants and timer defaults are protocol-critical; several inline destructors free directly with `kfree()`, so allocation provenance must match exactly.

## `sources/bpf-next/include/net/x25device.h`

- Purpose: tiny helper for translating received X.25 device frames into skb metadata.
- Important symbols/configuration: `x25_type_trans()` sets `skb->dev`, resets MAC header, marks packet as `PACKET_HOST`, returns `htons(ETH_P_X25)`.
- Dependencies: `sk_buff`, net_device, X.25 Ethertype definitions.
- Integration role: receive-path adapter similar to other `type_trans` helpers.
- Risks/study notes: assumes all such frames are host packets and does not inspect payload.

## `sources/bpf-next/include/net/xdp.h`

- Purpose: central XDP core definitions for buffer/frame memory models, RXQ metadata, fragment handling, frame conversion, memory registration, metadata kfuncs, and program execution.
- Important symbols/configuration: `enum xdp_mem_type`, `struct xdp_rxq_info`, `xdp_buff`, `xdp_frame`, fragment flags `XDP_FLAGS_*`, helpers for init/prepare/length/frag attach, conversion helpers between `xdp_buff`, `xdp_frame`, and `skb`, memory registration APIs, metadata enums/macros, RSS hash type enum, and `bpf_prog_run_xdp()`.
- Dependencies: BPF program dispatch, page_pool, skb shared-info layout, netdevice feature flags, optional `CONFIG_NET` support for metadata kfunc registration/feature flags.
- Integration role: this is the core internal contract between NIC drivers, page-pool/memory providers, AF_XDP, and BPF/XDP execution.
- Risks/study notes: tailroom reservation and `skb_shared_info` layout are critical invariants; fragment APIs can silently fail on `MAX_SKB_FRAGS`; little-endian micro-optimization in `xdp_init_buff()` depends on struct packing assumptions; driver misuse of `data_meta` or missing tailroom is explicitly treated as a bug.

## `sources/bpf-next/include/net/xdp_priv.h`

- Purpose: private internal type for XDP memory allocator registry entries.
- Important symbols/configuration: `struct xdp_mem_allocator` stores `xdp_mem_info`, allocator/page_pool union, rhashtable node, and RCU head.
- Dependencies: `rhashtable`, `page_pool`, `xdp.h`.
- Integration role: shared only because tracing or internal core files need the concrete allocator object shape.
- Risks/study notes: comments say it is private to `net/core/xdp.c`; external use would be layering leakage.

## `sources/bpf-next/include/net/xdp_sock.h`

- Purpose: AF_XDP internal socket/UMEM/map definitions plus TX metadata helper hooks.
- Important symbols/configuration: `struct xdp_umem`, `xsk_map`, `xdp_sock`; socket state enum (`XSK_READY`, `XSK_BOUND`, `XSK_UNBOUND`); `XDP_UMEM_SG_FLAG`; driver-facing `struct xsk_tx_metadata_ops`; config-gated helpers for generic receive, map redirect/flush, and TX metadata submission/completion.
- Dependencies: BPF maps, workqueues, mm/page ownership, xsk queues/pools, sk_buff, optional `CONFIG_XDP_SOCKETS`.
- Integration role: internal bridge between AF_XDP socket state, BPF XSK maps, UMEM lifetime, and device TX metadata offload support.
- Risks/study notes: `struct sock` must remain first in `xdp_sock`; metadata helpers are intentionally permissive and silently no-op on absent metadata, so drivers cannot assume requests are always present; feature-disabled stubs return `-ENOTSUPP`/`-EOPNOTSUPP` or do nothing.

## `sources/bpf-next/include/net/xdp_sock_drv.h`

- Purpose: driver integration API for AF_XDP zero-copy pools, buffer allocation, DMA mapping, and TX metadata extraction.
- Important symbols/configuration: chunk-size minimums, `NETDEV_XDP_ACT_XSK`, `struct xsk_cb_desc`, many `xsk_*` helpers under `CONFIG_XDP_SOCKETS` for pool sizing, DMA mapping, buffer alloc/free, multi-buffer fragment chaining, metadata validation/access, and need-wakeup state.
- Dependencies: `xdp_sock.h`, `xsk_buff_pool.h`, driver DMA APIs, `xdp_buff_xsk` container layout.
- Integration role: the concrete driver-side façade over the lower-level `xp_*` pool primitives.
- Risks/study notes: multi-buffer handling uses a pool-owned `xskb_list`, so frag ordering/lifetime must be respected; `xsk_buff_free()` drains frag list if head has frags; TX metadata validation only checks flag bits and otherwise drops invalid metadata silently.

## `sources/bpf-next/include/net/xfrm.h`

- Purpose: the primary internal IPsec/XFRM header defining states, policies, modes, offload contracts, protocol registration, helper APIs, and many inline policy/address/refcount utilities.
- Important symbols/configuration: protocol IDs/macros (`XFRM_PROTO_*`, aligners, module aliases), major structs `xfrm_state`, `xfrm_policy`, `xfrm_dst`, `xfrm_dev_offload`, `sec_path`, registration interfaces (`xfrm_type`, `xfrm_type_offload`, `xfrm_mode_cbs`, manager callbacks, AF info/protocol handlers), and extensive inline helpers for address matching, refcounting, policy checks, offload, marks, and skb control blocks.
- Dependencies: almost every networking/IPsec subsystem: sockets, dst/routing, IPv4/IPv6, netlink, audit, GRO, device offload, optional XFRM/IPv6/sysctl/BTF/audit/offload/migrate configs.
- Integration role: this is the internal ABI and coordination layer for SAD/SPD management, packet transform application, route bundling, hardware offload, mode/type modularization, socket policy inheritance, and netlink/PF_KEY key-manager interaction.
- Risks/study notes: extremely config-sensitive with many inline stubs; struct layouts are externally consumed by mode/type/offload modules and BPF/BTF hooks; RCU/refcount/lifetime rules are pervasive; policy and state matching depend on subtle address/family/mode semantics; skb control-block reuse is dense and easy to misuse outside intended call paths.

## `sources/bpf-next/include/net/xsk_buff_pool.h`

- Purpose: AF_XDP buffer-pool core definitions and low-level pool/DMA helpers shared by AF_XDP core and zero-copy drivers.
- Important symbols/configuration: `struct xdp_buff_xsk`, `xsk_dma_map`, `xsk_buff_pool`, private-space macros `XSK_PRIV_MAX`, helper macros `XSK_CHECK_PRIV_TYPE`, `XSK_TX_COMPL_FITS`, and many `xp_*` primitives for pool creation, device assignment, DMA map/unmap, buffer allocation, raw address translation, and metadata access.
- Dependencies: AF_XDP UAPI, DMA mapping, XDP core, page-backed UMEM, queue objects.
- Integration role: this is the backing storage and address/DMA translation layer behind `xdp_sock_drv.h` convenience wrappers.
- Risks/study notes: aligned vs unaligned chunk handling is central (`chunk_mask`, address extraction helpers); DMA page entries reuse low address bits as flags (`XSK_NEXT_PG_CONTIG_MASK`), so assumptions about page alignment are baked in; many helpers expose raw addresses and metadata pointers, so callers must preserve pool invariants.

## `sources/bpf-next/include/pcmcia/ciscode.h`

- Purpose: static PCMCIA manufacturer/product identifier constants for known cards.
- Important symbols/configuration: `MANFID_*` and `PRODID_*` values for many vendors/devices.
- Dependencies: used by card identification tables and match logic elsewhere.
- Integration role: a registry-like constant header, not executable logic.
- Risks/study notes: values are effectively ABI for legacy device matching; additions are straightforward but existing values should remain stable.

## `sources/bpf-next/include/pcmcia/cisreg.h`

- Purpose: constants for PCMCIA/CardBus CIS register offsets and bitfields.
- Important symbols/configuration: `CISREG_*` offsets, `COR_*`, `CCSR_*`, `PRR_*`, `SCR_*`, `ESR_*`, CardBus function register offsets/flags, and Zoomed Video indirect-addressing register definitions.
- Dependencies: card configuration code interpreting CIS register blocks.
- Integration role: shared low-level register vocabulary for PCMCIA socket/card drivers.
- Risks/study notes: purely numeric definitions, but register semantics are hardware-facing and bit-exact.

## `sources/bpf-next/include/pcmcia/cistpl.h`

- Purpose: comprehensive PCMCIA CIS tuple code/structure definitions used to parse configuration information stored on cards.
- Important symbols/configuration: tuple IDs (`CISTPL_*`), many parsed tuple structs (`cistpl_device_t`, `cistpl_config_t`, `cistpl_cftable_entry_t`, LAN/modem/IDE function-extension structs, etc.), `cisparse_t` union, and `tuple_t` iterator buffer descriptor.
- Dependencies: legacy PCMCIA parsing code and drivers reading CIS metadata.
- Integration role: defines the in-memory parse representation for raw tuple streams and subtype-specific payloads.
- Risks/study notes: numerous fixed-size arrays and packed-ish layouts reflect the on-card format; parser code must respect bounds like `CISTPL_MAX_*`; many fields are variable-length or subtype-dependent, especially `funce` payloads.

## `sources/bpf-next/include/pcmcia/device_id.h`

- Purpose: macro helpers for building kernel PCMCIA device-ID match table entries.
- Important symbols/configuration: large family of `PCMCIA_DEVICE_*`, `PCMCIA_MFC_DEVICE_*`, `PCMCIA_PFC_DEVICE_*`, and fake-CIS variants encoding combinations of match flags, manufacturer/card IDs, product strings/hashes, function/device numbers, and CIS override file names.
- Dependencies: kernel-only consumers of the PCMCIA device ID struct and its `PCMCIA_DEV_ID_MATCH_*` flags.
- Integration role: reduces boilerplate and standardizes match-table initialization in PCMCIA drivers.
- Risks/study notes: these are pure initializer macros, so correctness depends on the underlying struct field names and flag meanings staying stable; hashes and strings must correspond exactly to CIS content for matching to work.
