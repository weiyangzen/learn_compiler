## `sources/bpf-next/net/6lowpan/ndisc.c`
- Purpose: plugs 6LoWPAN-specific Neighbor Discovery behavior into generic IPv6 ND via `lowpan_ndisc_ops`, mainly for IEEE 802.15.4 short-address handling.
- Important symbols: `lowpan_ndisc_parse_options()`, `lowpan_ndisc_update()`, `lowpan_ndisc_opt_addr_space()`, `lowpan_ndisc_fill_addr_option()`, `lowpan_ndisc_prefix_rcv_add_addr()`. All are compiled only under `CONFIG_IEEE802154_6LOWPAN`.
- Dependencies: generic ND helpers from `<net/ndisc.h>`, address configuration from `<net/addrconf.h>`, and internal 6LoWPAN/802.15.4 helpers from `"6lowpan_i.h"`.
- Integration role: parses source/target LL address ND options with 1-unit 802.15.4 short-address length, updates per-neighbour cached short address under neighbour lock, emits ND options for outgoing RS/NS/NA/Redirect, and adds prefix-derived short-address IPv6 addresses on RA processing.
- Risks: the update path intentionally reacts only on `NEIGH_UPDATE_F_OVERRIDE`; comment says this may be questionable. Invalid short-address option lengths are dropped quietly with debug logs. Behavior is no-op for non-802.15.4 link layers.
- Study notes: `nd_802154_opt_array` and `nd_802154_opts_{src,tgt}_lladdr` are the key glue fields in `struct ndisc_options`; address endianness conversion is explicit via `ieee802154_{be16_to_le16,le16_to_be16}`.

## `sources/bpf-next/net/6lowpan/nhc.c`
- Purpose: registry and dispatcher for 6LoWPAN next-header compression (NHC) modules.
- Important symbols: global table `lowpan_nexthdr_nhcs[NEXTHDR_MAX + 1]`, spinlock `lowpan_nhc_lock`, lookup helper `lowpan_nhc_by_nhcid()`, public APIs `lowpan_nhc_check_compression()`, `lowpan_nhc_do_compression()`, `lowpan_nhc_do_uncompression()`, `lowpan_nhc_add()`, `lowpan_nhc_del()`.
- Dependencies: IPv6 next-header values, `sk_buff` mutation helpers, and `struct lowpan_nhc` definition from `nhc.h`.
- Integration role: outbound path indexes NHC handlers by IPv6 `hdr->nexthdr`; inbound path scans registered handlers by NHC ID/mask match on the compressed packet byte stream.
- Risks: comment documents a race window around module unload between compression check and actual compression; current mitigation is to fail the packet. Registry allows only one handler per `nexthdr`, so RFC6282 and RFC7400 variants cannot coexist for the same protocol in this table.
- Study notes: uncompression restores `hdr->nexthdr` and resets `skb` transport header; `synchronize_net()` after delete ensures readers are drained before module memory can vanish.

## `sources/bpf-next/net/6lowpan/nhc.h`
- Purpose: shared ABI for NHC modules plus macros to define/register them.
- Important symbols: `struct lowpan_nhc`, `LOWPAN_NHC(...)`, `module_lowpan_nhc(...)`, exported function prototypes for add/del/compress/uncompress.
- Dependencies: core kernel module APIs, `sk_buff`, IPv6, and 6LoWPAN headers.
- Integration role: each concrete NHC module instantiates a `static const struct lowpan_nhc` and uses `module_lowpan_nhc()` to hook module init/exit into the central registry.
- Risks: header declares `struct lowpan_nhc *lowpan_nhc_by_nexthdr(u8 nexthdr);` but this file set exposes no implementation here; consumers must rely only on actually linked definitions elsewhere.
- Study notes: `nexthdrlen` is part of the interface and drives `skb_pull()` / reserved-space logic in `nhc.c`, so even “ID-only” modules still need a coherent length.

## `sources/bpf-next/net/6lowpan/nhc_dest.c`
- Purpose: declares RFC6282 Destination Options NHC descriptor.
- Important symbols: ID/mask constants `0xe6/0xfe`, `LOWPAN_NHC(nhc_dest, ..., NEXTHDR_DEST, 0, ..., NULL, NULL)`.
- Dependencies: only `nhc.h`.
- Integration role: registers a placeholder handler for `NEXTHDR_DEST` matching RFC6282 ID space.
- Risks: both `compress` and `uncompress` are `NULL`, so registry presence advertises the ID but actual processing in `nhc.c` will fail with `-ENOENT` or `-ENOTSUPP`.
- Study notes: same pattern repeats across several extension-header stubs.

## `sources/bpf-next/net/6lowpan/nhc_fragment.c`
- Purpose: declares RFC6282 Fragment Header NHC descriptor.
- Important symbols: ID/mask `0xe4/0xfe`, `NEXTHDR_FRAGMENT`.
- Dependencies: `nhc.h`.
- Integration role: module registration only.
- Risks: no actual compression/uncompression callbacks.
- Study notes: competes for the single `NEXTHDR_FRAGMENT` slot in the global registry.

## `sources/bpf-next/net/6lowpan/nhc_ghc_ext_dest.c`
- Purpose: declares RFC7400 generic-header-compression destination extension handler metadata.
- Important symbols: ID/mask `0xb6/0xfe`, `ghc_ext_dest`.
- Dependencies: `nhc.h`.
- Integration role: registers RFC7400 ID mapping for `NEXTHDR_DEST`.
- Risks: callbacks are `NULL`; also conflicts at registry level with RFC6282 `nhc_dest` because both key on `NEXTHDR_DEST`.
- Study notes: this file shows the codebase models RFC7400 GHC as the same registry type as RFC6282 NHC.

## `sources/bpf-next/net/6lowpan/nhc_ghc_ext_frag.c`
- Purpose: declares RFC7400 fragmentation extension header metadata.
- Important symbols: ID/mask `0xb4/0xfe`, `ghc_ext_frag`.
- Dependencies: `nhc.h`.
- Integration role: registers GHC variant for `NEXTHDR_FRAGMENT`.
- Risks: same single-slot conflict and `NULL` callback limitations as other stubs.
- Study notes: length is `0`, so this is identification metadata only.

## `sources/bpf-next/net/6lowpan/nhc_ghc_ext_hop.c`
- Purpose: declares RFC7400 hop-by-hop extension header metadata.
- Important symbols: ID/mask `0xb0/0xfe`, `ghc_ext_hop`.
- Dependencies: `nhc.h`.
- Integration role: registers GHC hop extension ID.
- Risks: no implementation callbacks; registration collision possible with RFC6282 hop handler.
- Study notes: useful as a map of wire IDs even though behavior is stubbed.

## `sources/bpf-next/net/6lowpan/nhc_ghc_ext_route.c`
- Purpose: declares RFC7400 routing extension header metadata.
- Important symbols: ID/mask `0xb2/0xfe`, `ghc_ext_route`.
- Dependencies: `nhc.h`.
- Integration role: registers GHC route-extension ID.
- Risks: no callbacks; one-handler-per-`nexthdr` constraint applies.
- Study notes: mirrors `nhc_routing.c` with alternate wire ID family.

## `sources/bpf-next/net/6lowpan/nhc_ghc_icmpv6.c`
- Purpose: declares RFC7400 ICMPv6 compression metadata.
- Important symbols: ID/mask `0xdf/0xff`, `ghc_icmpv6`, `NEXTHDR_ICMP`.
- Dependencies: `nhc.h`.
- Integration role: allows registry lookup by ICMPv6 next-header and by compressed-ID byte.
- Risks: no callbacks means inbound packets with this ID will warn and fail.
- Study notes: exact-mask `0xff` means full-byte ID match, unlike many extension handlers using `0xfe`.

## `sources/bpf-next/net/6lowpan/nhc_ghc_udp.c`
- Purpose: declares RFC7400 UDP compression metadata.
- Important symbols: ID/mask `0xd0/0xf8`, `ghc_udp`, `NEXTHDR_UDP`.
- Dependencies: `nhc.h`.
- Integration role: alternate UDP handler registration for RFC7400 GHC.
- Risks: directly conflicts with the implemented RFC6282 UDP handler in `nhc_udp.c` because registry key is `NEXTHDR_UDP`.
- Study notes: the code here makes the registry design limitation very visible.

## `sources/bpf-next/net/6lowpan/nhc_hop.c`
- Purpose: declares RFC6282 Hop-by-Hop Options NHC metadata.
- Important symbols: ID/mask `0xe0/0xfe`, `nhc_hop`.
- Dependencies: `nhc.h`.
- Integration role: registration stub for `NEXTHDR_HOP`.
- Risks: no actual processing callbacks.
- Study notes: same pattern as other RFC6282 extension-header stubs.

## `sources/bpf-next/net/6lowpan/nhc_ipv6.c`
- Purpose: declares RFC6282 IPv6-in-IPv6 next-header compression metadata.
- Important symbols: ID/mask `0xee/0xfe`, `nhc_ipv6`, `NEXTHDR_IPV6`.
- Dependencies: `nhc.h`.
- Integration role: makes IPv6 encapsulation type recognizable to the NHC registry.
- Risks: callbacks are `NULL`; operational support is incomplete.
- Study notes: unlike UDP, pure metadata only.

## `sources/bpf-next/net/6lowpan/nhc_mobility.c`
- Purpose: declares RFC6282 Mobility Header compression metadata.
- Important symbols: ID/mask `0xe8/0xfe`, `nhc_mobility`.
- Dependencies: `nhc.h`.
- Integration role: registration stub for `NEXTHDR_MOBILITY`.
- Risks: no compress/uncompress implementation.
- Study notes: another protocol ID mapping entry.

## `sources/bpf-next/net/6lowpan/nhc_routing.c`
- Purpose: declares RFC6282 Routing Header compression metadata.
- Important symbols: ID/mask `0xe2/0xfe`, `nhc_routing`.
- Dependencies: `nhc.h`.
- Integration role: registration stub for `NEXTHDR_ROUTING`.
- Risks: implementation absent; conflicts possible with RFC7400 route-extension module.
- Study notes: same module pattern as adjacent files.

## `sources/bpf-next/net/6lowpan/nhc_udp.c`
- Purpose: full RFC6282 UDP next-header compression and uncompression implementation.
- Important symbols: port-compression constants, `udp_uncompress()`, `udp_compress()`, `LOWPAN_NHC(nhc_udp, ..., sizeof(struct udphdr), ...)`.
- Dependencies: `nhc.h`, generic 6LoWPAN helpers like `lowpan_fetch_skb()`, `lowpan_push_hc_data()`, and per-link metadata via `lowpan_dev()` / `lowpan_802154_cb()`.
- Integration role: handles all four RFC6282 UDP port-compression modes, always carries checksum inline, reconstructs UDP length from frame context on decompression.
- Risks: checksum-elision bit is explicitly unsupported and treated as failure; `BUG()` guards supposedly unreachable port-mode decoding. Length inference depends on link-layer metadata and `skb->len`, so malformed lower-layer size bookkeeping can corrupt semantics.
- Study notes: `nexthdrlen = sizeof(struct udphdr)` is what allows `nhc.c` to skip the original transport header after compression.

## `sources/bpf-next/net/802/Kconfig`
- Purpose: build configuration for generic IEEE 802.x protocol support pieces.
- Important symbols/config: `STP`, `GARP`, `MRP`; `GARP` selects `STP`, `STP` selects `LLC`.
- Dependencies: Kconfig-level only.
- Integration role: gates compilation of STP SAP demux plus GARP/MRP registration-protocol implementations.
- Risks: none in code, but `GARP`/`MRP` are standalone tristates and may be enabled independently of VLAN features that use them.
- Study notes: `MRP` has no implicit `STP`/`LLC` dependency here because it uses Ethernet packet type, unlike GARP.

## `sources/bpf-next/net/802/Makefile`
- Purpose: object composition for `net/802`.
- Important symbols/config: maps `CONFIG_LLC`/`CONFIG_ATALK` to `psnap.o`, `CONFIG_STP` to `stp.o`, `CONFIG_GARP` to `garp.o`, `CONFIG_MRP` to `mrp.o`.
- Dependencies: kernel kbuild.
- Integration role: shows which protocol helpers are reused across subsystems, especially `psnap.o` shared by LLC and AppleTalk.
- Risks: build-only file; no runtime logic.
- Study notes: `fc.o` and `fddi.o` are independent device helpers under `CONFIG_NET_FC` and `CONFIG_FDDI`.

## `sources/bpf-next/net/802/fc.c`
- Purpose: helper routines to allocate and format Fibre Channel network devices.
- Important symbols: `fc_header()`, `fc_setup()`, exported `alloc_fcdev()`, `fc_header_ops`.
- Dependencies: FC device definitions (`<linux/fcdevice.h>`), netdevice API, SNAP/ARP constants.
- Integration role: supplies `hard_header` construction for FC netdevices, adding an LLC/SNAP header for IPv4/ARP traffic because those paths call `dev->hard_header` directly.
- Risks: only IPv4/ARP get SNAP encapsulation here; other protocols get bare FC header. Return of negative header length when destination is unresolved follows classic netdevice convention and callers must honor it.
- Study notes: `fc_setup()` sets device type `ARPHRD_IEEE802`, MTU `2024`, and broadcast address all-`0xFF`.

## `sources/bpf-next/net/802/fddi.c`
- Purpose: FDDI header construction, receive-type translation, and device allocation helpers.
- Important symbols: `fddi_header()`, exported `fddi_type_trans()`, `fddi_setup()`, exported `alloc_fddidev()`.
- Dependencies: FDDI device definitions, Ethernet protocol constants, socket buffer helpers.
- Integration role: transmit path builds either SNAP or 802.2 LLC header; receive path decodes header type, advances `skb`, and derives `skb->pkt_type`.
- Risks: receive path assumes mostly SNAP frames; unsupported/odd encapsulations get limited treatment. Unresolved destination returns negative header length like Ethernet.
- Study notes: `fddi_type_trans()` is the core demux hook for upper layers and checks broadcast/multicast/promiscuous cases manually.

## `sources/bpf-next/net/802/garp.c`
- Purpose: implementation of IEEE 802.1D Generic Attribute Registration Protocol state machine and PDU handling.
- Important symbols: large `garp_applicant_state_table`, attribute RB-tree helpers, PDU builders/parsers, exported lifecycle/API functions `garp_request_join/leave()`, `garp_init/uninit_applicant()`, `garp_register/unregister_application()`.
- Dependencies: LLC/STP infrastructure, multicast list management, timers, RB trees, RCU, `struct garp_application` ABI from `<net/garp.h>`.
- Integration role: each application instance attaches to a netdevice port, keeps applicant state per attribute, periodically transmits PDUs, receives GARP PDUs through STP demux, and backs VLAN GVRP.
- Risks: parser code is subtle; `dlen = sizeof(*ga) - ga->len` in `garp_pdu_parse_attr()` looks suspicious because length subtraction direction is inverted relative to expected payload-length extraction. Most operations assume valid `dev->garp_port`/applicant pointers from callers. Timer and RCU shutdown ordering matters.
- Study notes: pending messages are batched in `app->pdu`, then converted into LLC UI frames targeting `app->app->proto.group_address`.

## `sources/bpf-next/net/802/mrp.c`
- Purpose: IEEE 802.1Q Multiple Registration Protocol implementation, modeled after GARP but with vector-attribute encoding and an extra periodic state machine input.
- Important symbols: `mrp_applicant_state_table`, `mrp_tx_action_table`, attribute RB-tree helpers, vector-attribute builders/parsers, exported `mrp_request_join/leave()`, applicant/app registration APIs.
- Dependencies: raw packet delivery via `packet_type`, timers, RCU, `<net/mrp.h>`.
- Integration role: backs MVRP and any other MRP application by maintaining applicant state, packing consecutive attribute events into compact vectors, transmitting to multicast MAC, and parsing incoming PDUs.
- Risks: parser/encoder complexity is high; correctness depends on strict offset arithmetic and base-3 event packing. Like GARP, many call sites assume valid applicant pointers. `sizeof(struct mrp_skb_cb) + len <= skb->cb` is guarded, but overlarge attributes are rejected only at request time.
- Study notes: unlike GARP, MRP receive path hooks through `dev_add_pack()` on a dedicated EtherType, not via LLC/STP.

## `sources/bpf-next/net/802/psnap.c`
- Purpose: SNAP data-link layer registration and demux on top of LLC SAP `0xAA`.
- Important symbols: global `snap_list`, `snap_sap`, `find_snap_client()`, `snap_rcv()`, `snap_request()`, exported `register_snap_client()` / `unregister_snap_client()`.
- Dependencies: LLC SAP APIs, datalink abstraction from `<net/datalink.h>`, RCU list walking.
- Integration role: protocols register a 5-byte SNAP descriptor and callback; incoming SNAP frames are matched and forwarded, outgoing packets prepend the 5-byte SNAP header then send through LLC.
- Risks: only exact 5-byte descriptor matches are supported. Unknown SNAP frames are dropped. Lifetime safety relies on RCU plus `synchronize_net()` on unregister.
- Study notes: `header_length = 5 + 3` encodes SNAP plus 802.2 LLC header size for clients.

## `sources/bpf-next/net/802/stp.c`
- Purpose: SAP-level demultiplexer for STP and GARP traffic received over LLC BPDU SAP.
- Important symbols: `stp_pdu_rcv()`, `stp_proto_register()`, `stp_proto_unregister()`, `garp_protos[]`, `stp_proto`, `sap_registered`.
- Dependencies: LLC SAP open/close APIs, `struct stp_proto` ABI, Ethernet address helpers, RCU.
- Integration role: opens the BPDU SAP lazily on first protocol registration, routes multicast destinations `01:80:c2:00:00:20-2f` to per-address GARP consumers, and all others to the single STP consumer.
- Risks: only one non-GARP STP consumer exists globally. GARP slot selection uses the last MAC byte and assumes the reserved range. Incorrect group address registration could index wrong slot.
- Study notes: receive handler validates LLC SSAP/DSAP/control before dispatching.

## `sources/bpf-next/net/8021q/Kconfig`
- Purpose: build configuration for VLAN support and optional GVRP/MVRP helpers.
- Important symbols/config: `VLAN_8021Q`, `VLAN_8021Q_GVRP`, `VLAN_8021Q_MVRP`.
- Dependencies: `VLAN_8021Q_GVRP` selects `GARP`; `VLAN_8021Q_MVRP` selects `MRP`.
- Integration role: controls whether VLAN module includes control-plane propagation protocols in addition to basic 802.1Q/802.1ad device support.
- Risks: build-time only.
- Study notes: base option covers both 802.1Q and 802.1ad VLAN interfaces.

## `sources/bpf-next/net/8021q/Makefile`
- Purpose: object composition for VLAN subsystem.
- Important symbols/config: always builds `vlan_core.o` when `VLAN_8021Q` is `y/m` via `subst m,y`, and builds module `8021q.o` from `vlan.o`, `vlan_dev.o`, `vlan_netlink.o`, optional `vlan_gvrp.o`, `vlan_mvrp.o`, `vlanproc.o`.
- Dependencies: kbuild.
- Integration role: separates core receive/offload helpers from the main VLAN module.
- Risks: none at runtime.
- Study notes: `vlan_core.o` being forced in-tree when module is `m` is a notable build detail for shared helpers.

## `sources/bpf-next/net/8021q/vlan.c`
- Purpose: main VLAN module entry point plus device registration/unregistration, ioctl compatibility path, per-net init, and netdevice notifier handling.
- Important symbols: `register_vlan_dev()`, `unregister_vlan_dev()`, `vlan_check_real_dev()`, `register_vlan_device()`, `vlan_device_event()`, `vlan_ioctl_handler()`, `vlan_proto_init()`, `vlan_cleanup_module()`.
- Dependencies: `vlan.h`, `vlanproc.h`, rtnetlink, notifier chain, proc, GVRP/MVRP helpers, net namespace infrastructure.
- Integration role: creates VLAN netdevices over Ethernet underlays, maintains links to real devices, responds to underlay events (MTU/address/feature/up-down/unregister), manages automatic VID 0 filter programming, and exposes legacy ioctl control.
- Risks: many state transitions rely on RTNL and correct `vlan_info` lifetime; underlay unregister path must cope with `vlan_info` disappearing on last VID. Legacy ioctl path is still mutating live state and should be read with that compatibility burden in mind.
- Study notes: first VLAN on a real device initializes GVRP/MVRP applicants; last VLAN tears them down. `NETDEV_PRE_TYPE_CHANGE` explicitly blocks underlay type changes while VLANs exist.

## `sources/bpf-next/net/8021q/vlan.h`
- Purpose: shared VLAN internal ABI: group lookup structures, inline helpers, feature helpers, and cross-file declarations.
- Important symbols: `struct vlan_group`, `struct vlan_info`, `vlan_proto_idx()`, `vlan_group_{get,set}_device()`, `vlan_find_dev()`, `vlan_tnl_features()`, `vlan_group_for_each_dev`, config-gated GVRP/MVRP wrappers.
- Dependencies: `if_vlan.h`, list/u64 stats headers, many forward declarations.
- Integration role: centralizes how VLAN devices are indexed by protocol and VID using split arrays for O(1) lookup.
- Risks: `vlan_group_set_device()` assumes the per-part array has already been allocated; callers must preallocate via `vlan_group_prealloc_vid()`. `vlan_group_for_each_dev` scans the entire protocol×VID space, which is simple but not cheap.
- Study notes: memory ordering between preallocation and lookup is explicitly paired with `smp_wmb()` / `smp_rmb()`.

## `sources/bpf-next/net/8021q/vlan_core.c`
- Purpose: VLAN receive fast path, VLAN-info/VID bookkeeping, and GRO/offload helpers.
- Important symbols: `vlan_do_receive()`, exported `__vlan_find_dev_deep_rcu()`, exported `vlan_dev_real_dev()`, VID management APIs `vlan_vid_add/del()`, `vlan_vids_add_by_dev()`, `vlan_filter_push_vids()`, GRO callbacks `vlan_gro_receive()` / `vlan_gro_complete()`.
- Dependencies: `vlan.h`, GRO framework, VLAN HW filter ndo hooks, RCU/call_rcu.
- Integration role: maps hardware-accelerated VLAN-tagged packets to VLAN devices, updates per-CPU stats, maintains underlay VID reference counts and hardware RX filter programming, and registers packet offloads for 802.1Q/802.1ad.
- Risks: VID bookkeeping must stay balanced because `refcount` on `vlan_vid_info` drives hardware filter lifetime. `vlan_do_receive()` may reinsert header depending on flags and port type; that path mutates skb layout carefully.
- Study notes: deep lookup climbs master-upper devices when lower slave devices themselves do not own `grp`, which matters for bonding/team topologies.

## `sources/bpf-next/net/8021q/vlan_dev.c`
- Purpose: netdevice implementation for VLAN virtual interfaces.
- Important symbols: TX/header functions `vlan_dev_hard_header()`, `vlan_dev_hard_start_xmit()`, lifecycle ops `vlan_dev_{init,open,stop,free}()`, QoS map APIs `vlan_dev_set_{ingress,egress}_priority()`, `vlan_dev_change_flags()`, `vlan_setup()`, `vlan_netdev_ops`, optional MACsec/FCoE/netpoll passthroughs.
- Dependencies: Ethernet/macsec/ethtool APIs, `vlan.h`, `vlanproc.h`, lower-device ndo delegation.
- Integration role: makes VLAN devices look like ordinary Ethernet netdevices while forwarding almost all actual I/O and capability handling to the real device, optionally inserting software VLAN headers or HW accel tags.
- Risks: many behaviors depend on `VLAN_FLAG_REORDER_HDR`, `LOOSE_BINDING`, `BRIDGE_BINDING`, `GVRP`, `MVRP`; state interactions are subtle. Stats are per-CPU and partially 32-bit (`rx_errors`, `tx_dropped`). Real-device address sync and unicast filter sync can be error-prone if callers violate open/close sequencing.
- Study notes: `ndo_fill_forward_path` records VLAN encapsulation into path context; `vlan_dev_init()` also acquires a tracked ref on the real device via `netdev_hold()`.

## `sources/bpf-next/net/8021q/vlan_gvrp.c`
- Purpose: VLAN-specific binding of generic GARP to GVRP.
- Important symbols: multicast address `GARP_GVRP_ADDRESS`, `vlan_gvrp_app`, wrappers `vlan_gvrp_request_join/leave()`, applicant init/uninit, module-global init/uninit.
- Dependencies: `<net/garp.h>`, VLAN private data.
- Integration role: when enabled on an 802.1Q VLAN device, requests join/leave for the VLAN ID on the real device’s GARP applicant.
- Risks: silently no-ops for 802.1ad VLANs; functionality depends entirely on generic GARP machinery and caller-set `VLAN_FLAG_GVRP`.
- Study notes: attribute payload is the VLAN ID in network byte order.

## `sources/bpf-next/net/8021q/vlan_mvrp.c`
- Purpose: VLAN-specific binding of generic MRP to MVRP.
- Important symbols: multicast address `MRP_MVRP_ADDRESS`, `vlan_mrp_app`, wrappers mirroring GVRP.
- Dependencies: `<net/mrp.h>`, VLAN private data.
- Integration role: advertises VLAN membership using EtherType-based MVRP on the real device.
- Risks: same 802.1Q-only restriction as GVRP; correctness depends on generic MRP vector-attribute engine.
- Study notes: `pkttype.type = htons(ETH_P_MVRP)` and `version = 0` define the on-wire application identity.

## `sources/bpf-next/net/8021q/vlan_netlink.c`
- Purpose: rtnetlink control plane for VLAN link creation and reconfiguration.
- Important symbols: `vlan_policy`, `vlan_validate()`, `vlan_changelink()`, `vlan_newlink()`, `vlan_fill_info()`, `vlan_link_ops`, `vlan_netlink_init/fini()`.
- Dependencies: netlink attribute validation APIs, `vlan.h`, rtnl link registration.
- Integration role: powers `ip link add ... type vlan` and netlink introspection/update of protocol, VID, flags, and QoS mappings.
- Risks: newlink does partial setup before calling `register_vlan_dev()`, so cleanup paths matter; code explicitly frees egress priority mappings if setup fails. MTU validation is delegated partly to the underlay via `netif_reduces_vlan_mtu()`.
- Study notes: `fill_info()` serializes both ingress and egress QoS mappings by iterating arrays and RCU-linked lists.

## `sources/bpf-next/net/8021q/vlanproc.c`
- Purpose: `/proc/net/vlan` interface for legacy inspection of VLAN configuration and stats.
- Important symbols: `vlan_proc_init/cleanup()`, `vlan_proc_add_dev()`, `vlan_proc_rem_dev()`, seq ops for `config`, `vlandev_seq_show()`.
- Dependencies: procfs, seq_file, net namespaces, `vlan.h`.
- Integration role: exposes per-net summary listing plus one proc entry per VLAN device with counters and QoS map dumps.
- Risks: diagnostic-only, but device-specific proc entry name must not clash with literal `"config"`. Output reads RCU-protected egress map chains.
- Study notes: name-type strings mirror the legacy VLAN naming policy stored in `struct vlan_net`.

## `sources/bpf-next/net/8021q/vlanproc.h`
- Purpose: header for optional procfs integration.
- Important symbols: declarations of `vlan_proc_*` functions and CONFIG_PROC_FS stubs.
- Dependencies: conditional on procfs config.
- Integration role: lets main VLAN code call proc helpers unconditionally.
- Risks: none.
- Study notes: stub macros preserve call sites without extra ifdefs.

## `sources/bpf-next/net/9p/Kconfig`
- Purpose: build configuration for the 9P core and transport modules.
- Important symbols/config: `NET_9P`, transports `NET_9P_FD`, `NET_9P_VIRTIO`, `NET_9P_XEN`, `NET_9P_USBG`, `NET_9P_RDMA`, and `NET_9P_DEBUG`.
- Dependencies: several options imply/select transport prerequisites like `INET`, `UNIX`, `VIRTIO`, `XEN`, `INFINIBAND`.
- Integration role: separates protocol core from transport backends and optional debug logging.
- Risks: build-time only; RDMA is explicitly marked experimental.
- Study notes: base `NET_9P` selects `NETFS_SUPPORT`, indicating integration with the kernel netfs layer.

## `sources/bpf-next/net/9p/Makefile`
- Purpose: object composition for 9P core and transports.
- Important symbols/config: `9pnet.o` from `mod.o client.o error.o protocol.o trans_common.o`; separate transport modules from single `trans_*.o`.
- Dependencies: kbuild.
- Integration role: shows protocol core is transport-agnostic and transports are modular add-ons.
- Risks: none at runtime.
- Study notes: each transport is a separate module target such as `9pnet_fd.o`, `9pnet_virtio.o`.

## `sources/bpf-next/net/9p/client.c`
- Purpose: main 9P client session, request/fid management, RPC engine, and high-level protocol operations.
- Important symbols: protocol helpers `p9_is_proto_{dotl,dotu}()`, request alloc/lookup/refcounting (`p9_tag_alloc()`, `p9_tag_lookup()`, `p9_req_put()`), callback `p9_client_cb()`, RPC paths `p9_client_rpc()` / `p9_client_zc_rpc()`, client lifecycle `p9_client_create()/destroy()`, and the long list of operation wrappers (`attach`, `walk`, `open`, `read`, `write`, `stat`, `xattrwalk`, etc.).
- Dependencies: `net/9p` public headers, transport module callbacks, `protocol.h`, tracepoints, idr, kmem caches, netfs writeback structures.
- Integration role: owns per-client transport, negotiated `msize`/protocol version, request and fid ID spaces, sync/async response handling, zero-copy transport use when available, and marshals all core 9P messages.
- Risks: concurrency is dense. Request lifetime depends on carefully balanced refcounts across sender, receiver, and caller. Signal interruption interacts with flush/cancel semantics. RDMA and zero-copy paths have special cases around buffer allocation and iterator rollback. `p9_tag_cleanup()` logs leftover requests but only decrements refs, so leaks can persist if external refs survive.
- Study notes: `p9_client_prepare_req()` auto-sizes request/response buffers using `p9_msg_buf_size()`. Version negotiation can downgrade `proto_version` and shrink `msize`. `BeginDisconnect` permits only `TCLUNK`.

## `sources/bpf-next/net/9p/error.c`
- Purpose: maps Plan 9 textual error strings to Linux errno values.
- Important symbols: `struct errormap`, static `errmap[]`, hash table `hash_errmap`, `p9_error_init()`, `p9_errstr2errno()`.
- Dependencies: jhash, hashtable APIs, 9P public constants.
- Integration role: non-`dotl` error replies are parsed in `client.c` and converted through this table.
- Risks: unknown server strings are logged and mapped to `ESERVERFAULT`. `p9_errstr2errno()` writes a NUL terminator at `errstr[len]`, so caller must ensure writable space beyond the received bytes.
- Study notes: initialization seeds a fixed hash table; there is no dynamic learning path despite the TODO comment.

## `sources/bpf-next/net/9p/mod.c`
- Purpose: 9P module entry point plus transport-module registry and debug plumbing.
- Important symbols: debug global `_p9_debug()` under `CONFIG_NET_9P_DEBUG`, transport list/lock, `v9fs_register_trans()`, `v9fs_unregister_trans()`, `v9fs_get_trans_by_name()`, `v9fs_get_default_trans()`, `v9fs_put_trans()`, `init_p9()`, `exit_p9()`.
- Dependencies: module loader, transport ABI, client/error init.
- Integration role: lets transport backends self-register, supports on-demand module loading by name, initializes client request cache and error mappings at module load.
- Risks: default transport selection falls back through a fixed priority list and then any registered transport; behavior depends on module availability at runtime.
- Study notes: transport lookup grabs module refs with `try_module_get()`, so callers must always `v9fs_put_trans()`.

## `sources/bpf-next/net/9p/protocol.c`
- Purpose: wire-format support for 9P message sizing, serialization, deserialization, and helpers for stats/dirents.
- Important symbols: `p9_msg_buf_size()`, `p9pdu_{vreadf,vwritef,readf,prepare,finalize,reset}()`, `p9stat_free()`, `p9stat_read()`, `p9dirent_read()`, low-level `pdu_read()` / `pdu_write()` helpers.
- Dependencies: public 9P types, `protocol.h`, tracepoints, endian helpers, iterator copy helpers.
- Integration role: central marshalling layer used by all client RPCs; format strings encode typed fields (`b/w/d/q/s/u/g/Q/S/D/T/R/A/?`).
- Risks: format-string protocol is powerful but brittle; many cases `BUG()` on unexpected type/fmt mismatches. Some message types use coarse fixed buffer budgets (`4k`, `8k`) rather than exact sizing. `pdu_read()` returns remaining bytes rather than bytes copied, so callers must understand that convention.
- Study notes: optional marker `?` only emits/parses following fields for `9P2000.u`/`9P2000.L`, which is how legacy vs extended stat formats are handled.

## `sources/bpf-next/net/9p/protocol.h`
- Purpose: internal declarations for the protocol marshaling layer.
- Important symbols: prototypes for `p9_msg_buf_size()`, `p9pdu_vwritef()`, `p9pdu_readf()`, `p9pdu_prepare()`, `p9pdu_finalize()`, `p9pdu_reset()`, `pdu_read()`.
- Dependencies: 9P client/fcall types from included translation units.
- Integration role: shared interface used by `client.c` and transport-side code within the subsystem.
- Risks: minimal; header is intentionally narrow.
- Study notes: no public UAPI here; this is subsystem-internal.

## `sources/bpf-next/net/9p/trans_common.c`
- Purpose: tiny shared transport helper for releasing page arrays.
- Important symbols: exported `p9_release_pages()`.
- Dependencies: MM page refcounting.
- Integration role: reusable utility for transport backends doing page-pinned I/O.
- Risks: assumes each non-NULL page pointer owns one ref to drop.
- Study notes: LGPL-2.1 license differs from most neighboring GPL-only files because this is shared transport support.

## `sources/bpf-next/net/9p/trans_common.h`
- Purpose: declaration header for shared transport helpers.
- Important symbols: `p9_release_pages()`.
- Dependencies: none beyond implicit page type visibility at use sites.
- Integration role: lets multiple transport implementations use the shared page-release helper.
- Risks: none.
- Study notes: extremely small surface area; mainly an internal convenience header.
