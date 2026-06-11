## `sources/bpf-next/net/openvswitch/drop.h`
- Purpose: centralizes Open vSwitch-specific skb drop reasons and maps them into the kernel-wide `skb_drop_reason` subsystem namespace.
- Important symbols: `OVS_DROP_REASONS(R)` X-macro list, `enum ovs_drop_reason`, `ovs_kfree_skb_reason(struct sk_buff *skb, enum ovs_drop_reason reason)`.
- Dependencies: relies on `linux/skbuff.h` and `net/dropreason.h`, especially `SKB_DROP_REASON_SUBSYS_OPENVSWITCH` and shift constants.
- Integration role: gives OVS code a typed reason enum while still calling generic `kfree_skb_reason()`.
- Risks: enum values are ABI-like for tracing/diagnostics; changing order or inserting items carelessly can break reason interpretation. The X-macro pattern means additions must stay synchronized with the subsystem base calculation.
- Study notes: `__OVS_DROP_REASON` is a namespaced base, not a usable reason; actual values follow it.

## `sources/bpf-next/net/openvswitch/flow.c`
- Purpose: extracts flow keys from packets and maintains per-flow runtime stats.
- Important symbols: `ovs_flow_used_time()`, `ovs_flow_stats_update/get/clear()`, `key_extract()`, `key_extract_l3l4()`, `ovs_flow_key_extract()`, `ovs_flow_key_extract_userspace()`, IPv6 helpers like `get_ipv6_ext_hdrs()` and `parse_ipv6hdr()`.
- Dependencies: tightly coupled to `flow.h`, `flow_netlink.h`, `conntrack.h`, `datapath.h`, `vport.h`, and many core networking headers for IP/IPv6/MPLS/NSH/ND parsing.
- Integration role: this is the ingress normalization layer for OVS datapath matching. It converts `skb` state plus tunnel metadata into `struct sw_flow_key`, then later logic can hash/match that key.
- Risks: packet parsing mutates skb header pointers and sometimes data position; callers must expect that. Error handling distinguishes malformed packets from pull/linearization failures. Conntrack metadata overlaps with some protocol-specific key space, so userspace metadata validation matters.
- Risks: stats path mixes preallocated CPU0 stats with lazily allocated per-CPU stats under RCU and spinlocks; subtle races are handled, but this is concurrency-sensitive code.
- Study notes: VLAN parsing supports accelerated tags and stacked VLANs; ICMPv6 ND parsing zeroes fields on duplicate link-layer options instead of hard-failing; IPv6 fragment handling intentionally stops transport parsing for later fragments.

## `sources/bpf-next/net/openvswitch/flow.h`
- Purpose: defines the in-kernel OVS flow key, flow/mask/action/stat structures, and extraction/stat APIs.
- Important symbols: `struct sw_flow_key`, `struct sw_flow`, `struct sw_flow_mask`, `struct sw_flow_actions`, `struct sw_flow_stats`, `enum sw_flow_mac_proto`, `enum ofp12_ipv6exthdr_flags`, `sw_flow_key_is_nd()`.
- Dependencies: uses Linux tunnel, NSH, conntrack-label, cpumask, RCU, and Ethernet/IP types; layout assumes long-aligned comparison in flow table code.
- Integration role: shared contract between packet parsing, netlink encode/decode, flow table hashing/masking, conntrack integration, and action execution.
- Risks: `struct sw_flow_key` has unions with overlapping protocol/conntrack fields; validity depends on EtherType/protocol context. Layout changes are high-risk because `flow_table.c` compares and hashes raw ranges of this struct.
- Study notes: `tun_opts` stores variable-length tunnel options right-aligned via `TUN_METADATA_OFFSET()`, which is important for wildcard matching efficiency. `SW_FLOW_KEY_INVALID` is carried in `mac_proto` as a validity bit.

## `sources/bpf-next/net/openvswitch/flow_netlink.c`
- Purpose: converts between nested OVS netlink attributes and internal flow keys, masks, tunnel metadata, NSH metadata, and action lists.
- Important symbols: parsers `parse_flow_nlattrs()`, `ovs_nla_get_match()`, `ovs_nla_get_flow_metadata()`, encoders `ovs_nla_put_key()`, `ovs_nla_put_actions()`, action copier `ovs_nla_copy_actions()`, tunnel helpers `ip_tun_from_nlattr()` / `ip_tun_to_nlattr()`, NSH helpers `nsh_hdr_from_nlattr()` / `nsh_key_put_from_nlattr()`.
- Dependencies: depends on `flow.h`, `flow_netlink.h`, `drop.h`, `datapath.h`, conntrack helpers, and many kernel tunnel protocols (`geneve`, `vxlan`, `erspan`).
- Integration role: this is the userspace/kernel ABI translation layer for OVS flow programming and action installation.
- Risks: large validation surface. Attribute length tables (`ovs_key_lens`, `ovs_tunnel_key_lens`, `ovs_nsh_key_attr_lens`) must stay synchronized with UAPI enums and encoders. Exact-match mask synthesis copies key nlattrs and force-fills values to `0xff`, which is clever but fragile if new attrs have special semantics.
- Risks: action copying rewrites some actions into internal forms (`SET` to `SET_TO_MASKED`, nested sample/clone/check_pkt_len/dec_ttl expansions, tunnel-info actions with allocated `metadata_dst`). Free paths must mirror every transformed action type.
- Study notes: `match_validate()` derives which key/mask attrs are legal from the parsed packet type and protocol, rather than trusting userspace. `actions_may_change_flow()` drives deferred execution decisions for sample/clone/check_pkt_len branches.

## `sources/bpf-next/net/openvswitch/flow_netlink.h`
- Purpose: public internal header for flow netlink encode/decode helpers.
- Important symbols: declarations for `ovs_match_init()`, `ovs_nla_get_match()`, `ovs_nla_put_key()`, `ovs_nla_copy_actions()`, `ovs_nla_put_actions()`, UFID helpers, and `nsh_hdr_from_nlattr()`.
- Dependencies: includes `flow.h` and core netlink/tunnel headers.
- Integration role: used by datapath/flow-management code to parse userspace flow definitions and serialize flows back out.
- Risks: header is thin, but exported function set defines the module boundary for flow programming logic; signature changes ripple widely.
- Study notes: `ovs_tun_key_attr_size()` and `ovs_key_attr_size()` are sizing helpers for skb allocation before netlink serialization.

## `sources/bpf-next/net/openvswitch/flow_table.c`
- Purpose: implements OVS flow storage, masked lookup, UFID lookup, mask prioritization, table growth/rehash, and flow object allocation/free.
- Important symbols: `ovs_flow_alloc/free()`, `ovs_flow_tbl_init/destroy/flush/insert/remove()`, `ovs_flow_tbl_lookup[_stats|_exact|_ufid]()`, `ovs_flow_mask_key()`, `ovs_flow_masks_rebalance()`.
- Dependencies: uses `flow.h`, `flow_table.h`, `flow_netlink.h`, `datapath.h`, RCU, per-CPU counters, slab caches, and `jhash`.
- Integration role: core fast-path lookup structure for datapath packet classification. It stores flows by masked key hash and optionally by UFID.
- Risks: heavy RCU/per-CPU concurrency. Mask cache is intentionally approximate and can go stale across mask-array changes. The lookup path assumes BH-disabled access around per-CPU state. Range-based raw memory masking/hashing depends on exact struct alignment/layout from `flow.h`.
- Risks: mask array rebalance changes mask order based on usage counters; fairness logic uses zero-baselines rather than resetting per-CPU counters directly.
- Study notes: there are two hash tables: one for masked key lookup and one for UFID lookup. `stats[0]` storage is colocated after `struct sw_flow`, and `cpu_used_mask` points into the trailing allocation.

## `sources/bpf-next/net/openvswitch/flow_table.h`
- Purpose: declares flow table data structures and APIs.
- Important symbols: `struct mask_cache`, `struct mask_array`, `struct table_instance`, `struct flow_table`, plus lookup/insert/remove/rebalance prototypes.
- Dependencies: includes `flow.h` and core kernel container/networking headers.
- Integration role: shared definition layer for flow-table management across OVS datapath code.
- Risks: `mask_array` and `dp_meters` style flexible arrays use `__counted_by`; consumers must respect `count`/`max`. `mask_cache.cache_size` must remain power-of-two as enforced in implementation.
- Study notes: `ovs_flow_tbl_lookup_stats()` exposes internal mask/cache hit accounting, which is useful for performance analysis.

## `sources/bpf-next/net/openvswitch/meter.c`
- Purpose: implements OVS datapath meters, generic-netlink control plane, dynamic meter table sizing, and runtime token-bucket enforcement.
- Important symbols: `ovs_meter_cmd_set/get/del/features()`, `ovs_meter_execute()`, `dp_meter_create()`, `attach_meter()/detach_meter()`, `lookup_meter()`, `dp_meter_genl_family`.
- Dependencies: uses `meter.h`, `datapath.h`, generic netlink, RCU, and `struct ovs_flow_stats` for meter/band accounting.
- Integration role: backs `OVS_ACTION_ATTR_METER` semantics and exposes meter CRUD to userspace through the `OVS_METER_FAMILY` genl family.
- Risks: meter table is a direct hash slot array with `id % n_meters`; the code assumes sparse collisions are avoided by ID allocation policy, not chaining. Realloc/shrink logic avoids moving occupied high-half entries to preserve hash positions.
- Risks: runtime accounting uses millisecond deltas and per-band buckets in either bits or 1/1000 packets. Extremely delayed updates are clamped by `max_delta_t` to avoid overflow.
- Study notes: only drop bands are supported (`DP_MAX_BANDS` is 1 in the header). `OVS_METER_ATTR_CLEAR` actually controls whether stats are preserved on replace via `keep_stats`.

## `sources/bpf-next/net/openvswitch/meter.h`
- Purpose: defines meter data structures, limits, and external APIs.
- Important symbols: `struct dp_meter_band`, `struct dp_meter`, `struct dp_meter_instance`, `struct dp_meter_table`, constants `DP_MAX_BANDS`, `DP_METER_ARRAY_SIZE_MIN`, `DP_METER_NUM_MAX`.
- Dependencies: includes `flow.h` for shared stats type and forward-declares `struct datapath`.
- Integration role: shared state contract between meter control plane and packet execution path.
- Risks: `dp_meter_instance` is an open-addressed-style array without collision chains, so correctness depends on control-plane ID allocation discipline visible elsewhere. `dp_meter` uses bitfields for `kbps` and `keep_stats`.
- Study notes: band stats and meter stats reuse `struct ovs_flow_stats`, so semantics align with ordinary flow counters.

## `sources/bpf-next/net/openvswitch/openvswitch_trace.c`
- Purpose: tracepoint definition translation unit.
- Important symbols: `CREATE_TRACE_POINTS` before including `openvswitch_trace.h`.
- Dependencies: includes `linux/module.h` as a workaround for `tracepoint.h` expectations, then includes the trace header unless under sparse `__CHECKER__`.
- Integration role: emits the concrete tracepoint symbols for the OVS trace events declared in the header.
- Risks: this file is intentionally minimal; tracepoint generation is macro-driven and sensitive to include ordering.
- Study notes: the comment indicates a build/include quirk rather than OVS logic.

## `sources/bpf-next/net/openvswitch/openvswitch_trace.h`
- Purpose: declares OVS tracepoints for action execution and datapath upcalls.
- Important symbols: `TRACE_EVENT(ovs_do_execute_action, ...)` and `TRACE_EVENT(ovs_dp_upcall, ...)`.
- Dependencies: includes `linux/tracepoint.h` and `datapath.h`; references `sw_flow_key`, `dp_upcall_info`, skb metadata, and `nla_*` accessors.
- Integration role: observability surface for runtime packet/action behavior, especially key validity, recirculation, action type/length, and upcall routing.
- Risks: trace payload includes raw pointers (`dpaddr`, `skbaddr`, `keyaddr`, `action_data`); useful for debugging but not stable ABI. It dereferences `skb->dev->name`, so callers must only trace where skb device is valid.
- Study notes: `flow_key_valid` is derived from `SW_FLOW_KEY_INVALID` in `mac_proto`, making trace output directly reflect parsing success state.

## `sources/bpf-next/net/openvswitch/vport-geneve.c`
- Purpose: implements the OVS Geneve tunnel vport type.
- Important symbols: `geneve_tnl_create()`, `geneve_get_options()`, `ovs_geneve_vport_ops`, module init/exit registration.
- Dependencies: uses `geneve_dev_create_fb()`, `ovs_vport_alloc()`, `ovs_netdev_link()`, and tunnel option nlattrs (`OVS_TUNNEL_ATTR_DST_PORT`).
- Integration role: provides an OVS-managed netdevice-backed Geneve port in collect-metadata mode via the shared vport framework.
- Risks: creation requires a userspace-supplied destination port and tears down via `rtnl_delete_link()` on failure. The private `geneve_port` only stores dst port; all other tunnel behavior comes from the underlying Geneve device.
- Study notes: this module is mostly a thin adapter from OVS vport lifecycle to kernel Geneve device lifecycle.

## `sources/bpf-next/net/openvswitch/vport-gre.c`
- Purpose: implements the OVS GRE tunnel vport type using a GRETAP fallback device.
- Important symbols: `gre_tnl_create()`, `gre_create()`, `ovs_gre_vport_ops`.
- Dependencies: uses `gretap_fb_dev_create()`, `ovs_netdev_link()`, and vport lifecycle helpers.
- Integration role: supplies GRE L2 tunnel ports to the OVS datapath.
- Risks: much less configurable than VXLAN/Geneve in this file; no custom option parsing is exposed here. Failure handling depends on RTNL-protected device teardown.
- Study notes: like Geneve, this is a thin vport wrapper around an existing kernel tunnel device.

## `sources/bpf-next/net/openvswitch/vport-internal_dev.c`
- Purpose: implements OVS internal ports as synthetic netdevices.
- Important symbols: `internal_dev_xmit()`, `internal_dev_recv()`, `internal_dev_create/destroy()`, `ovs_is_internal_dev()`, `ovs_internal_dev_get_vport()`, `ovs_internal_dev_rtnl_link_register()`.
- Dependencies: uses `vport-netdev.h`, `datapath.h`, rtnetlink, ethtool, and Ethernet helpers.
- Integration role: this is the local datapath-facing netdevice type, including the special local port (`OVSP_LOCAL`).
- Risks: TX path re-injects packets into OVS via `ovs_vport_receive()`, so skb ownership and stats ordering matter. RX path forcibly resets dst/conntrack state before delivering into the host stack. Promiscuity is manually managed.
- Study notes: `do_setup()` sets `IFF_OPENVSWITCH`, `IFF_NO_QUEUE`, software offload features, and random MAC; `priv_destructor` is intentionally delayed until after successful registration.

## `sources/bpf-next/net/openvswitch/vport-internal_dev.h`
- Purpose: exposes internal-port helpers.
- Important symbols: `ovs_is_internal_dev()`, `ovs_internal_dev_get_vport()`, register/unregister functions.
- Dependencies: includes `datapath.h` and `vport.h`.
- Integration role: lets other OVS code identify internal devices and hook their lifecycle into global vport registration.
- Risks: minimal; correctness depends on `netdev_ops` identity check used by `ovs_is_internal_dev()`.
- Study notes: API is intentionally narrow.

## `sources/bpf-next/net/openvswitch/vport-netdev.c`
- Purpose: implements generic netdevice-backed OVS ports and tunnel-port attachment/detachment to the datapath.
- Important symbols: `ovs_netdev_link()`, `netdev_create()`, `netdev_destroy()`, `ovs_netdev_tunnel_destroy()`, `ovs_netdev_get_vport()`, receive hook `netdev_frame_hook()`.
- Dependencies: uses `datapath.h`, `vport.h`, `vport-internal_dev.h`, rtnetlink, netdevice upper/lower linkage, and skb tunnel metadata helpers.
- Integration role: common plumbing for physical NIC ports and tunnel netdevices. It registers an RX handler, links the netdevice under the datapath local device, and funnels ingress packets to `ovs_vport_receive()`.
- Risks: relies on RTNL and RCU ordering; detach path uses memory barriers to coordinate notifier-driven teardown with explicit destroy. `skb_share_check()` is required to avoid corrupting observers like `AF_PACKET`.
- Study notes: ARPHRD_ETHER ingress pushes Ethernet header checksum state back before handing to OVS; tunnel destroy may be triggered both explicitly and by underlying netdev deregistration.

## `sources/bpf-next/net/openvswitch/vport-netdev.h`
- Purpose: public internal header for generic netdevice-backed vport helpers.
- Important symbols: `ovs_netdev_get_vport()`, `ovs_netdev_link()`, `ovs_netdev_detach_dev()`, `ovs_netdev_tunnel_destroy()`, init/exit hooks.
- Dependencies: includes `linux/netdevice.h`, `linux/rcupdate.h`, and `vport.h`.
- Integration role: shared by tunnel vport modules and internal OVS code.
- Risks: small surface, but these functions are lifecycle-critical and RTNL/RCU sensitive per implementation.
- Study notes: split exists so tunnel-specific modules can reuse common attachment logic.

## `sources/bpf-next/net/openvswitch/vport-vxlan.c`
- Purpose: implements the OVS VXLAN tunnel vport type, including optional VXLAN GBP extension support.
- Important symbols: `vxlan_tnl_create()`, `vxlan_get_options()`, `vxlan_configure_exts()`, `ovs_vxlan_netdev_vport_ops`.
- Dependencies: uses kernel VXLAN support (`vxlan_dev_create()`), OVS tunnel nlattrs (`OVS_TUNNEL_ATTR_DST_PORT`, `OVS_TUNNEL_ATTR_EXTENSION`), and common vport-netdev helpers.
- Integration role: provides VXLAN tunnel ports in collect-metadata mode to the OVS datapath.
- Risks: requires userspace-supplied dst port; extension parsing only recognizes `OVS_VXLAN_EXT_GBP`. Configuration uses `VXLAN_F_COLLECT_METADATA` and `VXLAN_F_UDP_ZERO_CSUM6_RX`; behavior is largely delegated to the kernel VXLAN device.
- Study notes: unlike Geneve, this file parses a nested extension block and reflects it back through `get_options()`.

## `sources/bpf-next/net/openvswitch/vport.c`
- Purpose: core vport subsystem for registering vport types, allocating/freeing vport objects, mapping names to ports, and handling upcall port ID arrays and packet ingress/egress.
- Important symbols: `ovs_vport_init/exit()`, `ovs_vport_add/del()`, `ovs_vport_alloc/free()`, `ovs_vport_set_upcall_portids()`, `ovs_vport_find_upcall_portid()`, `ovs_vport_receive()`, `ovs_vport_send()`.
- Dependencies: uses `datapath.h`, `vport.h`, `vport-internal_dev.h`, RCU, modules, net namespaces, and skb helpers.
- Integration role: central abstraction layer between datapaths and concrete vport implementations.
- Risks: module autoload path unlocks `ovs_mutex` to `request_module()` and signals retry via `-EAGAIN`; callers must handle that workflow. Upcall port IDs are RCU-replaced arrays sized from a netlink payload and bounded by `nr_cpu_ids`.
- Risks: send path enforces MAC protocol vs device type invariants and MTU checks; incorrect `mac_proto` handling drops packets silently except stats/logging.
- Study notes: ingress scrubs packets crossing net namespaces before flow extraction. Upcall destination selection uses skb hash modulo a reciprocal-divide precomputed size.

## `sources/bpf-next/net/openvswitch/vport.h`
- Purpose: declares the vport abstraction, vport ops interface, creation parameters, and upcall stats structures.
- Important symbols: `struct vport`, `struct vport_parms`, `struct vport_ops`, `struct vport_portids`, `struct vport_upcall_stats_percpu`, helpers `vport_priv()`, `vport_from_priv()`, `ovs_vport_ops_register()`.
- Dependencies: includes `datapath.h`, netlink, skb, tunnel, reciprocal division, and stats synchronization headers.
- Integration role: common contract for all OVS port implementations and datapath callers.
- Risks: `vport_priv()` assumes the same alignment convention as `ovs_vport_alloc()`. `struct vport_ops.destroy()` must defer freeing until after RCU grace periods if the port was visible in datapath state.
- Study notes: `owner` in `struct vport_ops` is filled by the `ovs_vport_ops_register()` macro, not by each module manually.

## `sources/bpf-next/net/packet/Kconfig`
- Purpose: defines kernel config toggles for AF_PACKET support and its diagnostic interface.
- Important symbols/configuration: `config PACKET` (`tristate`, module name `af_packet`), `config PACKET_DIAG` (`depends on PACKET`, module name from Makefile is `af_packet_diag`).
- Dependencies: `PACKET_DIAG` is only available when `PACKET` is enabled.
- Integration role: build-time enablement for raw packet sockets, which matter operationally because OVS receive hooks explicitly mention coexistence with observers like `tcpdump`/`AF_PACKET`.
- Risks: disabling `PACKET` removes packet-socket tooling visibility; `PACKET_DIAG` is optional and defaults off.
- Study notes: help text explicitly frames `PACKET` as required for tools that talk directly to netdevices.

## `sources/bpf-next/net/packet/Makefile`
- Purpose: build rules for the packet socket subsystem objects.
- Important symbols/configuration: `obj-$(CONFIG_PACKET) += af_packet.o`, `obj-$(CONFIG_PACKET_DIAG) += af_packet_diag.o`, `af_packet_diag-y += diag.o`.
- Dependencies: controlled directly by the Kconfig symbols above.
- Integration role: confirms compilation units and module composition for packet socket support.
- Risks: minimal; standard kbuild wiring.
- Study notes: `af_packet_diag.o` is a composite object built from `diag.o`.
