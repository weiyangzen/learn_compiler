## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/flower/main.h`
- Purpose: central Flower offload interface/state header for the Netronome NFP driver. It defines feature flags, per-app/per-flow data structures, tunnel/LAG/QoS state, and the exported APIs used across Flower compilation, metadata, tunnel, QoS, and offload code.
- Important symbols/config:
  - Feature bits: `NFP_FL_FEATS_*`, enabled bits `NFP_FL_ENABLE_*`, and aggregate `NFP_FL_FEATS_HOST`.
  - Resource sizing: `NFP_FLOWER_MASK_ENTRY_RS`, `NFP_FLOWER_KEY_MAX_LW`, `NFP_FL_MASK_REUSE_TIME_NS`, stats ID bitfields `NFP_FL_STAT_ID_*`.
  - Core state: `struct nfp_flower_priv` owns flow tables, stats, tunnel offload lists, QoS/meter tables, conntrack tables, merge tables, neighbor/pre-tunnel tracking, and serialization locks.
  - Per-flow state: `struct nfp_fl_payload` carries metadata, compiled key/mask/action blobs, tunnel endpoint references, merge links, and pre-tunnel details.
  - Merge/pre-tunnel helpers: `nfp_flower_is_merge_flow()`, `nfp_flower_internal_port_can_offload()`.
- Dependencies: Linux TC flower (`flow_rule`, `flow_offload`), netdevices, workqueues, `rhashtable`, `idr/ida`, tunnel/bridge helpers, and `cmsg.h` wire-format structs.
- Integration role: contract layer tying together `match.c`, `metadata.c`, `offload.c`, `qos_conf.c`, and `tunnel_conf.c`; also exposes rhashtable parameter objects used by multiple modules.
- Risks:
  - `struct nfp_flower_priv` is highly stateful and lock-heavy; correctness depends on consistent lock ordering across modules.
  - `tc_flower_cookie == (unsigned long)flow_pay` is used to identify merge flows; this relies on pointer identity staying unique and never being confused with TC cookies.
  - Several feature bits gate ABI/wire behavior; mismatched firmware feature interpretation would cause incorrect message layouts.
- Study notes: start from `nfp_flower_priv`, then trace how `nfp_fl_payload` is populated, inserted into `flow_table`, transmitted, and later torn down.

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/flower/match.c`
- Purpose: compiles kernel `flow_rule` matches into the NFP Flower key/mask wire layout.
- Important symbols/config:
  - Layer compilers: `nfp_flower_compile_meta*`, `compile_port`, `compile_mac`, `compile_mpls`, `compile_tport`, `compile_vlan`, `compile_ipv4/ipv6`, tunnel compilers for GRE/UDP/Geneve.
  - `nfp_flower_compile_flow_match()` is the top-level serializer; it zeros key/mask buffers, appends sections in protocol-layer order, and records tunnel destination state in `nfp_fl_payload`.
  - QinQ behavior is gated by `NFP_FL_FEATS_VLAN_QINQ`; Geneve options are appended only if layer bits request them.
- Dependencies: `main.h` structs, `cmsg.h` match layouts, Linux flow dissector accessors, extack reporting, and tunnel offload list management (`nfp_tunnel_add_ipv4_off()`, `nfp_tunnel_add_ipv6_off()`).
- Integration role: consumes layer/size decisions from `offload.c:nfp_flower_calculate_key_layers()` and produces the byte arrays later wrapped by `offload.c:nfp_flower_xmit_flow()`.
- Risks:
  - Buffer construction is pointer-arithmetic driven; wrong layer sizing elsewhere would corrupt subsequent fields.
  - Tunnel endpoint side effects happen during compilation; failure after IPv4 endpoint insertion does not roll back here and must be handled by caller teardown.
  - Key length enforcement is only at the end via `NFP_FLOWER_KEY_MAX_LW`.
- Study notes: compare this file against the layer-selection logic in `offload.c`; they must stay perfectly aligned on field order and sizes.

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/flower/metadata.c`
- Purpose: manages flow metadata resources: stats context IDs, mask IDs, flow lookup tables, and initialization/cleanup of Flower-side hash tables.
- Important symbols/config:
  - Stats ID ring allocator: `nfp_get_stats_entry()` / `nfp_release_stats_entry()`.
  - Mask ID ring allocator and dedupe table: `nfp_mask_alloc()`, `nfp_add_mask_table()`, `nfp_check_mask_add()/remove()`.
  - Flow/stats mappings: `nfp_flower_search_fl_table()`, `nfp_flower_get_fl_payload_from_ctx()`, `stats_ctx_table_params`, `nfp_flower_table_params`.
  - Lifecycle: `nfp_compile_flow_metadata()`, `nfp_modify_flow_metadata()`, `nfp_flower_metadata_init()`, `nfp_flower_metadata_cleanup()`.
- Dependencies: Linux `circ_buf`, `rhashtable`, `jhash`, `jiffies`, conntrack zone/map types from `conntrack.h`, and app-private state from `main.h`.
- Integration role: called before flow insertion/transmit to assign host context and mask ownership; also receives stats updates from firmware via `nfp_flower_rx_flow_stats()`.
- Risks:
  - `nfp_search_mask_table()` matches only on `hash_key`, not mask bytes; a jhash collision would alias distinct masks to one `mask_id`.
  - `nfp_flower_metadata_init()` collapses many different init failures to `-ENOMEM`, reducing diagnosability.
  - Resource alloc/free paths are intertwined with flow-table insertion order; partial failures must preserve ring consistency.
- Study notes: the two key invariants are “stats context maps back to exactly one flow” and “mask IDs are reference-counted across identical masks.”

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/flower/offload.c`
- Purpose: main TC flower offload orchestration layer. It validates matches, computes NFP key layout, allocates/compiles flows, sends add/del/mod messages, and handles merged-flow and pre-tunnel flow special cases.
- Important symbols/config:
  - Validation masks: `NFP_FLOWER_WHITELIST_DISSECTOR`, tunnel-specific required dissectors, supported TCP/control flags.
  - Key calculation: `nfp_flower_calculate_key_layers()`.
  - Flow lifecycle: `nfp_flower_add_offload()`, `nfp_flower_del_offload()`, `nfp_flower_get_stats()`, `nfp_flower_repr_offload()`.
  - Merge support: `nfp_flower_can_merge()`, `nfp_flower_merge_action()`, `nfp_flower_merge_offloaded_flows()`, `nfp_flower_del_linked_merge_flows()`.
  - TC binding: `nfp_flower_setup_tc*()` for direct and indirect blocks.
- Dependencies: `match.c`, metadata management, action compilation (declared in `main.h`), conntrack helpers, QoS offload, tunnel helpers, repr/netdev helpers, and firmware control-message transport.
- Integration role: bridge between kernel TC callbacks and device-specific flow programming. This is the top-level entry for ingress flower rules and matchall QoS on representors.
- Risks:
  - Merge eligibility depends on interpreting action side effects into a synthetic mask bitmap; unsupported or newly added action opcodes can silently block merging.
  - Pre-tunnel validation is strict and ABI-sensitive; firmware feature differences (`DECAP_V2`, QinQ) materially change allowed matches/actions.
  - Flow teardown frees merged-flow relationships and tunnel state on best-effort basis even after transmit errors.
- Study notes: read in order: `nfp_flower_calculate_key_layers()` -> `nfp_flower_add_offload()` -> merge/pre-tunnel helpers -> `nfp_flower_del_offload()`.

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/flower/qos_conf.c`
- Purpose: implements QoS/police offload for ingress VF rate limiting and standalone TC action meter offload, plus periodic stats collection.
- Important symbols/config:
  - Wire structs: `nfp_police_config`, `nfp_police_stats_reply`.
  - Capability bits: `NFP_FL_QOS_PPS`, `NFP_FL_QOS_METER`; periodic polling interval `NFP_FL_QOS_UPDATE`.
  - Ingress matchall path: `nfp_flower_install_rate_limiter()`, `remove_rate_limiter()`, `stats_rate_limiter()`.
  - Action meter path: `nfp_setup_tc_act_offload()`, `nfp_act_install_actions()`, `nfp_act_remove_actions()`, `nfp_act_stats_actions()`.
  - Meter tracking: `meter_table`, `nfp_flower_setup_meter_entry()`, `nfp_flower_stats_meter_request_all()`.
- Dependencies: TC matchall/police APIs, `main.h` QoS/meter structs, control-message transport, repr helpers, delayed work, and rhashtable.
- Integration role: supports two offload surfaces:
  - per-representor ingress policing via `TC_SETUP_CLSMATCHALL`
  - generic police action objects via `TC_SETUP_ACT`
- Risks:
  - `qos_rate_limiters` is shared by per-port rate limiters and meter entries; scheduling/canceling the stats work depends on correct cross-feature reference counting.
  - Some unsupported conditions report extack then `continue` rather than fail immediately, so mixed action lists can partially skip entries.
  - Stats are delta-based from cached snapshots; missed polling cycles affect observed values.
- Study notes: separate “port QoS” from “action meter” mentally; they share wire format and stats workqueue but maintain different tables/state.

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/flower/tunnel_conf.c`
- Purpose: manages tunnel endpoint offload state, route/neighbour synchronization, MAC index offload, pre-tunnel rule programming, and tunnel keepalive handling.
- Important symbols/config:
  - Limits/flags: `NFP_FL_MAX_ROUTES`, `NFP_TUN_PRE_TUN_RULE_LIMIT`, `NFP_TUN_PRE_TUN_*`, `NFP_TUN_MAC_OFFLOAD_DEL_FLAG`.
  - Endpoint lists: IPv4/IPv6 offload caches and bulk writers `nfp_tun_write_ipv4_list()` / `nfp_tun_write_ipv6_list()`.
  - Neighbour handling: notifier `nfp_tun_neigh_event_handler()`, worker `nfp_tun_neigh_update()`, payload writer `nfp_tun_write_neigh()`.
  - MAC index sharing: `nfp_tun_offloaded_mac`, `nfp_tunnel_add_shared_mac()`, `nfp_tunnel_del_shared_mac()`.
  - Pre-tunnel programming: `nfp_flower_xmit_pre_tun_flow()` / `_del_flow()`.
- Dependencies: neighbour tables (`arp_tbl`, `nd_tbl`), routing lookups, representor/offloadable netdev helpers, `neigh_table_params` from `metadata.c`, and Flower state from `main.h`.
- Integration role: firmware-facing control plane for encapsulation/decapsulation support. `match.c` and `offload.c` record tunnel endpoint usage; this file keeps firmware’s route/MAC/neighbour state coherent with Linux networking state.
- Risks:
  - `nfp_tunnel_request_route_v4()` and `_v6()` call `dev_put(netdev)` on the shared failure path even when `netdev` may never have been initialized after a failed lookup; that is a visible error-prone pattern.
  - `nfp_tun_write_neigh()` combines table mutation, flow linking, and firmware transmit under `predt_lock`; long or failing paths can amplify contention.
  - `nfp_tunnel_config_stop()` destroys `ipv6_off_lock` but not `ipv4_off_lock`, an asymmetry worth checking.
- Study notes: the pre-tunnel/neighbor linkage revolves around matching `loc_mac`/`rem_mac` and writing `host_ctx`/VLAN info into neighbor payload extensions.

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfd3/dp.c`
- Purpose: NFD3 datapath implementation for TX, RX, control queue handling, metadata prepend/parse, checksum/TSO offload, XDP/XSK fast paths, and NAPI polling.
- Important symbols/config:
  - TX ring gating: `nfp_nfd3_tx_ring_should_wake()/stop()`, `nfp_nfd3_tx_ring_stop()`.
  - TX prep: `nfp_nfd3_tx_tso()`, `nfp_nfd3_tx_csum()`, `nfp_nfd3_prep_tx_meta()`, `nfp_nfd3_tx()`.
  - Completion paths: `nfp_nfd3_tx_complete()`, `nfp_nfd3_xdp_complete()`.
  - RX parsing: `nfp_nfd3_parse_meta()`, `nfp_nfd3_rx_csum()`, `nfp_nfd3_rx()`, `nfp_nfd3_poll()`.
  - Control plane data path: `nfp_nfd3_ctrl_tx_one()`, `nfp_ctrl_rx_one()`, `nfp_nfd3_ctrl_poll()`.
- Dependencies: `nfd3.h` descriptor layout, core `nfp_net` TX/RX helpers, TLS/IPsec hooks, XDP/AF_XDP support, port redirection via `nfp_app_dev_get()`, and control-message handlers.
- Integration role: this is the runtime packet I/O engine for NFD3 hardware. Flower control messages eventually traverse the control queue handled here, while representor/port redirection uses parsed metadata `portid`.
- Risks:
  - Metadata prepend/parsing is ABI-sensitive; `meta_id` encoding order in `nfp_nfd3_prep_tx_meta()` must stay exactly aligned with firmware expectations.
  - RX path multiplexes normal traffic, control messages, redirect-to-repr traffic, XDP, and TLS/IPsec; subtle ordering bugs can affect ownership and DMA sync correctness.
  - Error recovery in TX maps/unmaps head and frags manually; ring bookkeeping correctness is critical under partial DMA failure.
- Study notes: follow the packet lifecycle in three lanes: normal skb TX/RX, control message TX/RX, and XDP/XSK zero-copy reuse.

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfd3/ipsec.c`
- Purpose: small helper that sets NFD3 TX checksum flags correctly for IPsec offloaded skbs.
- Important symbols/config:
  - `nfp_nfd3_ipsec_tx()` inspects `xfrm_state`, `xfrm_offload`, outer IP version, and transport vs tunnel mode to select `NFD3_DESC_TX_*_CSUM` flags.
- Dependencies: Linux XFRM/IPsec metadata and `struct nfp_nfd3_tx_desc` from `nfd3.h`.
- Integration role: called from `dp.c:nfp_nfd3_tx()` instead of generic checksum setup when IPsec offload is active.
- Risks:
  - Only UDP/TCP inner/transport protocols are handled; other L4 protocols silently result in no checksum flag setup.
  - No encapsulation flag handling here; correctness depends on the firmware’s IPsec metadata semantics and `nfp_nfd3_prep_tx_meta()`.
- Study notes: this file is intentionally narrow; read it together with the `CONFIG_NFP_NET_IPSEC` branches in `dp.c` and `nfd3.h`.

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfd3/nfd3.h`
- Purpose: shared NFD3 descriptor definitions and datapath function prototypes.
- Important symbols/config:
  - TX descriptor bit definitions: `NFD3_DESC_TX_EOP`, `NFD3_DESC_TX_*`.
  - `struct nfp_nfd3_tx_desc`: exact packed host TX descriptor ABI, including DMA address split, LSO/checksum/VLAN fields, and union views.
  - `struct nfp_nfd3_tx_buf`: software shadow state for skb/XDP/XSK buffers, DMA address, fragment index, packet count, and real length.
  - `CONFIG_NFP_NET_IPSEC` stub for `nfp_nfd3_ipsec_tx()`.
- Dependencies: consumed by `dp.c`, `rings.c`, and `xsk.c`; relies on surrounding `nfp_net` types declared elsewhere.
- Integration role: single source of truth for the NFD3 TX descriptor layout and the common function surface of the NFD3 datapath implementation.
- Risks:
  - Packed descriptor layout is hardware ABI; field changes would be device-breaking.
  - `nfp_nfd3_tx_buf` uses unions to overlay skb/frag/xdp and fragment-state flags; misuse across normal/XDP/XSK rings can corrupt ownership semantics.
- Study notes: memorize `offset_eop`, `flags`, and `vals8[1]` usage; they are central to the ring code.

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfd3/rings.c`
- Purpose: allocates, frees, resets, and introspects NFD3 TX rings, and defines the exported `nfp_dp_ops` for this datapath version.
- Important symbols/config:
  - Ring lifecycle: `nfp_nfd3_tx_ring_alloc()`, `_reset()`, `_free()`, `_bufs_alloc()`, `_bufs_free()`.
  - XSK/XDP cleanup path: `nfp_nfd3_xsk_tx_bufs_free()`.
  - Debug dump: `nfp_nfd3_print_tx_descs()`.
  - Capability mask: `NFP_NFD3_CFG_CTRL_SUPPORTED`.
  - Registration object: `const struct nfp_dp_ops nfp_nfd3_ops`.
- Dependencies: core `nfp_net` ring structures, DMA allocation APIs, XSK helpers, and descriptor definitions in `nfd3.h`.
- Integration role: plugs NFD3-specific behavior into the generic `nfp_net` datapath framework and manages ring memory/resources across open/close/reset flows.
- Risks:
  - Reset code assumes device is stopped and manually walks outstanding descriptors; correctness depends on `fidx`/`nr_frags` consistency.
  - XDP ring buffer allocation/freeing uses RX-style DMA mappings for reusable pages; mismatched ownership would leak or double-free pages.
- Study notes: `nfp_nfd3_ops` is the concise map of what NFD3 overrides versus generic datapath code.

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfd3/xsk.c`
- Purpose: AF_XDP/NAPI path for NFD3: zero-copy RX, XDP execution, XSK TX completion/submission, and skb fallback for redirected representor traffic.
- Important symbols/config:
  - XDP TX reuse: `nfp_nfd3_xsk_tx_xdp()`.
  - RX main loop: `nfp_nfd3_xsk_rx()`.
  - skb fallback for non-local portid traffic: `nfp_nfd3_xsk_rx_skb()`.
  - TX completion/submission: `nfp_nfd3_xsk_complete()`, `nfp_nfd3_xsk_tx()`, `nfp_nfd3_xsk_tx_free()`.
  - Poll entry: `nfp_nfd3_xsk_poll()`.
- Dependencies: AF_XDP pool APIs, XDP core helpers, `nfd3.h` descriptors, generic `nfp_net_xsk` helpers, and `nfp_app_dev_get()` for redirected packets/control messages.
- Integration role: specialized datapath when an XSK pool is attached; it bypasses normal skb allocation for the main RX/TX data path but still interoperates with control traffic and representor delivery.
- Risks:
  - AF_XDP mode assumes dynamic metadata layout and manually mutates `xdp->data`; parser/metadata errors directly affect packet bounds.
  - Completion logic distinguishes reused RX buffers from user TX descriptors via `is_xsk_tx`; mistakes here would break buffer recycling/accounting.
  - Non-zero `meta.portid` packets are copied into skbs, reducing zero-copy behavior for redirected traffic.
- Study notes: compare with `dp.c` RX/XDP path; the control flow is similar, but ownership is through XSK buffers instead of page frags.
