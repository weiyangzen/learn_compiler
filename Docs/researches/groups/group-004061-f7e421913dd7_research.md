## `sources/bpf-next/net/hsr/hsr_main.h`
Private HSR/PRP core header: defines protocol timing constants, tag/supervision/RCT wire layouts, port/private state, and protocol-operation vtable. Important symbols are the `hsr_priv` state machine (`ports`, node DBs, timers, sequence numbers, `proto_ops`), packed header structs (`hsr_ethhdr`, `hsr_sup_tag`, `prp_rct`), and helpers that pack/unpack path/LSDU bits and PRP sequence/LSDU checks. It depends on kernel netdevice/SKB/list/RCU/timer facilities plus UAPI HSR definitions, and integrates all HSR source files through shared ABI-sensitive layout and inline parsing helpers. Main risks are bitfield/endian assumptions called out in comments, reliance on packed casts between tag types, and pointer arithmetic over SKB tails for PRP RCT parsing; study this first when tracing on-wire format handling.

## `sources/bpf-next/net/hsr/hsr_netlink.c`
Implements both RTNL link creation for `hsr` devices and a generic-netlink control/status channel for node/ring events. Key pieces are `hsr_policy`, `hsr_newlink()` validation of slave/interlink/protocol/version combinations, `hsr_fill_info()` export of runtime config, async notifications `hsr_nl_ringerror()`/`hsr_nl_nodedown()`, and query handlers `hsr_get_node_status()`/`hsr_get_node_list()`. It depends on `hsr_main.h`, device/frame registry helpers, rtnetlink/genetlink, and integrates userspace management with the internal node database and port model. Risks: many error paths depend on RCU lifetime and skb/nla sizing; node-list dumping restarts on `-EMSGSIZE`, and `genlmsg_multicast()` return values are ignored for notifications.

## `sources/bpf-next/net/hsr/hsr_netlink.h`
Small interface header exposing HSR netlink init/exit and the two async notification helpers. Dependencies are minimal: module/ethernet headers plus forward declarations of `hsr_priv`/`hsr_port`. Its integration role is to decouple callers that report ring errors or node-down events from the netlink implementation. Study note: it is purely API surface, so behavior lives entirely in `hsr_netlink.c`.

## `sources/bpf-next/net/hsr/hsr_slave.c`
Handles enslaved-port RX interception and slave device setup/teardown. Core symbols are `hsr_handle_frame()` (RX handler), `hsr_check_dev_ok()` admission policy, `hsr_portdev_setup()`, `hsr_add_port()`, and `hsr_del_port()`. It depends on HSR core/device/forwarding/framing code and kernel bridge/netdevice APIs; integration-wise it is the glue between ordinary Ethernet netdevices and HSR’s forwarding engine. Risks include subtle SKB header rewriting (`skb_push`, reset header/len), protocol acceptance differences between HSR and PRP/SAN, and stateful cleanup ordering around promiscuity, upper-dev links, and PRP MAC restoration.

## `sources/bpf-next/net/hsr/hsr_slave.h`
Declares slave-port management and provides inline accessors from a netdevice back to `struct hsr_port` under RTNL or RCU. Important pieces are `hsr_port_get_rtnl()` and `hsr_port_get_rcu()`, both gated by `hsr_port_exists()` checking the RX handler identity. Integration role is concurrency-safe lookup shared by RX paths and control paths. Risk is modest but central: correctness assumes `dev->rx_handler` uniquely identifies HSR ownership.

## `sources/bpf-next/net/hsr/prp_dup_discard_test.c`
KUnit coverage for PRP duplicate-discard sequence tracking. It builds minimal `hsr_node`/`hsr_frame_info` test fixtures, then exercises `prp_register_frame_out()` across forward, duplicate, timeout, out-of-sequence, and late-LAN-B cases, with helper assertions inspecting the sequence-block xarray. Dependencies are HSR framing internals and KUnit, so this is tightly coupled to the sequence-block implementation rather than black-box behavior. Study note: these tests document intended duplicate-discard semantics better than comments do; risk is that they assume internal data structure layout and timing constants directly.

## `sources/bpf-next/net/ieee802154/6lowpan/6lowpan_i.h`
Internal 6LoWPAN header for IEEE 802.15.4 support. It defines RX-result enums, fragmentation dispatch values, fragment queue key/wrapper structs, and the internal function surface for RX, TX, fragmentation, and IPHC decompression. Dependencies include IEEE 802.15.4 netdev APIs, inet fragmentation, and generic 6LoWPAN helpers. Integration-wise it is the shared contract across `core.c`, `rx.c`, `tx.c`, and `reassembly.c`; study this first to map data/control flow.

## `sources/bpf-next/net/ieee802154/6lowpan/Kconfig`
Build knob for `CONFIG_IEEE802154_6LOWPAN`, gated on generic `6LOWPAN`. Its role is purely configuration: enabling the IEEE 802.15.4-specific 6LoWPAN module. Risk/study note: this file is simple, but it explains the feature boundary between generic 6LoWPAN support and this link-layer binding.

## `sources/bpf-next/net/ieee802154/6lowpan/Makefile`
Build recipe for the 6LoWPAN-over-802.15.4 module, producing `ieee802154_6lowpan.o` from `core.o rx.o reassembly.o tx.o`. Integration role is to show the subsystem split: link management, RX path, fragmentation/reassembly, and TX path. Study note: useful as an architectural index.

## `sources/bpf-next/net/ieee802154/6lowpan/core.c`
Registers the `lowpan` rtnl link type and manages the lifecycle of lowpan netdevices bound to underlying WPAN devices. Important symbols are `lowpan_setup()`, `lowpan_newlink()`/`lowpan_dellink()`, `lowpan_open()`/`lowpan_stop()` with global `open_count`, and the notifier that deletes lowpan devices when the backing WPAN device unregisters. It depends on `6lowpan_i.h`, generic lowpan helpers, rtnetlink, and IEEE 802.15.4 device state; integration-wise it is the top-level module init/exit and virtual-interface creator. Risks: `open_count` is global across devices, so RX packet-type registration is subsystem-wide not per-netdev; lifetime handling with backing `wdev` references and `wdev->ieee802154_ptr->lowpan_dev` must stay consistent.

## `sources/bpf-next/net/ieee802154/6lowpan/reassembly.c`
Implements 6LoWPAN fragment reception, inet-frag queue management, reassembly, and related sysctls/per-net state. Key symbols are `fq_find()`, `lowpan_frag_queue()`, `lowpan_frag_reasm()`, `lowpan_get_cb()`, `lowpan_frag_rcv()`, and the `lowpan_frags`/pernet/sysctl setup. Dependencies are heavy on generic IP fragment infrastructure, jhash/rhashtable, 6LoWPAN RX helpers, and IEEE 802.15.4 address parsing. Risks center on fragment queue correctness and memory pressure: offsets are in 8-byte units, FRAG1 gets early protocol handling before full reassembly, and error paths free or enqueue SKBs with subtle ownership conventions.

## `sources/bpf-next/net/ieee802154/6lowpan/rx.c`
Ingress dispatcher from raw IEEE 802.15.4 frames to IPv6/6LoWPAN processing. It validates MAC/header constraints in `lowpan_rx_h_check()`, attaches the skb to the lowpan netdevice in `lowpan_rcv()`, and then runs a prioritized handler chain for IPHC, fragmentation, raw IPv6, and several explicitly unsupported dispatch types. Dependencies include MAC802154 helpers, generic 6LoWPAN compression code, and the reassembly module. Risks: dispatch parsing is byte-oriented and unsupported formats are dropped with warnings; buffer sharing/unsharing decisions are performance-sensitive and correctness depends on manipulating the right header pointers.

## `sources/bpf-next/net/ieee802154/6lowpan/tx.c`
Transmit path: builds 6LoWPAN/802.15.4 headers, compresses IPv6, and fragments oversized datagrams. Important symbols are `lowpan_header_create()`, `lowpan_header()`, `lowpan_xmit()`, and fragmentation helpers `lowpan_alloc_frag()`, `lowpan_xmit_fragment()`, `lowpan_xmit_fragmented()`. It depends on neighbor discovery, generic lowpan compression, IEEE 802.15.4 header builders, and the private skb headroom convention storing `lowpan_addr_info` before `skb->data`. Risks are ABI-sensitive buffer layout and fragmentation math: the code assumes enough headroom for private address metadata, mixes compressed and original lengths to compute `dgram_offset`, and increments a per-device fragment tag without visible locking here.

## `sources/bpf-next/net/ieee802154/Kconfig`
Top-level IEEE 802.15.4 menu and feature toggles. Important options are `IEEE802154`, socket support, experimental `NL802154`, and inclusion of the 6LoWPAN sub-Kconfig. Integration role is feature composition for the whole subsystem. Study note: it shows that legacy `ieee802154_*` netlink and newer `nl802154` can coexist, with the latter partly gated as experimental.

## `sources/bpf-next/net/ieee802154/Makefile`
Build composition for the IEEE 802.15.4 stack: core, legacy netlink, nl802154, header ops, sysfs, PAN management, tracing, plus socket and always-built `6lowpan/`. It is a compact map of subsystem boundaries and trace-specific CFLAGS. Study note: useful for locating where control plane (`netlink.c`, `nl-*.c`, `nl802154.c`) and dataplane (`header_ops.c`, `pan.c`, 6lowpan) split.

## `sources/bpf-next/net/ieee802154/core.c`
Core registration/lifecycle for `wpan_phy` devices and `wpan_dev` interfaces. Key symbols are the global RCU-protected `cfg802154_rdev_list`, `wpan_phy_new/register/unregister/free`, namespace migration via `cfg802154_switch_netns()`, netdevice notifier bookkeeping, and init/exit wiring for sysfs, legacy netlink, and nl802154. Dependencies span `cfg802154`, rtnetlink, device model, sysfs, and both netlink frontends; integration-wise this is the subsystem root object manager. Risks: mixed RTNL/RCU/waitqueue lifetime rules are dense, netns rollback is manual, and notifier handling must tolerate repeated `NETDEV_UNREGISTER`.

## `sources/bpf-next/net/ieee802154/core.h`
Internal definition of `struct cfg802154_registered_device` and lookup helpers. The struct binds driver ops, lifecycle counters, interface lists/generations, and the embedded `wpan_phy`, with alignment requirements for `wpan_phy_priv()` usage. Integration role is to standardize the internal driver object shared by control and dataplane code. Study note: the comments about protection domains and field ordering matter for any future modification.

## `sources/bpf-next/net/ieee802154/header_ops.c`
Implements 802.15.4 MAC header serialization/parsing and payload-size calculation. Important routines are `ieee802154_hdr_push()/pull()/peek()/peek_addrs()`, beacon/MAC-command builders, security-header helpers, and `ieee802154_max_payload()`. It depends on public 802.15.4 structs and MAC/netdevice helpers, and is the binary-layout authority used by both lowpan TX and higher-level MAC management. Risks: many paths do raw `memcpy` into packed wire images, intra-PAN omission changes address lengths dynamically, and security-header lengths depend on mode tables.

## `sources/bpf-next/net/ieee802154/ieee802154.h`
Internal declarations for the legacy IEEE 802.15.4 generic-netlink family and its command handlers, plus helper macros for building `genl_small_ops`. Integration role is to define the API between `netlink.c` and the handler files `nl-mac.c`/`nl-phy.c`. Study note: this is the legacy control plane, distinct from `nl802154.h`.

## `sources/bpf-next/net/ieee802154/netlink.c`
Registers the legacy `nl802154_family` generic-netlink family and provides helper constructors for request/reply/multicast messages. Key symbols are `ieee802154_nl_create()`, `ieee802154_nl_mcast()`, `ieee802154_nl_new_reply()`, `ieee802154_nl_reply()`, and the `ieee802154_ops` table binding legacy commands to handlers. Dependencies are the policy exported from `nl_policy.c` and handler implementations in `nl-mac.c`/`nl-phy.c`. Risk/study note: message sequencing uses a global spinlock-protected counter; most actual validation lives in handler code.

## `sources/bpf-next/net/ieee802154/nl-mac.c`
Legacy netlink handlers for MAC/MLME operations, interface enumeration, MAC parameter updates, and extensive LLSEC table management. Important symbols include `ieee802154_nl_get_dev()`, request handlers like `associate_req`, `start_req`, `scan_req`, `set_macparams`, and the LLSEC parse/fill/dump/add/delete helpers for keys, devices, devkeys, and security levels. It depends on netdevice/MLME ops, legacy policy definitions, and driver-provided `llsec` callbacks; integration-wise it is the main userspace control surface for the older API. Risks are high due to large attribute-validation surface, mixed locking (`rtnl`, device refs, LLSEC table locks), and duplication with newer `nl802154` concepts.

## `sources/bpf-next/net/ieee802154/nl-phy.c`
Legacy netlink handlers for PHY enumeration and adding/removing virtual 802.15.4 interfaces. Core routines are `ieee802154_nl_fill_phy()`, `ieee802154_list_phy()/dump_phy()`, and `ieee802154_add_iface()/del_iface()`. It depends on the core rdev list, `rdev-ops.h` wrappers, rtnetlink, and driver virtual-interface ops. Risks: string attributes must be NUL-terminated, add/delete paths juggle phy/device references and RTNL, and it still uses deprecated virtual-intf driver hooks.

## `sources/bpf-next/net/ieee802154/nl802154.c`
Newer, larger generic-netlink control plane for cfg802154/wpan devices. Important areas are attribute-to-object resolution (`__cfg802154_*_from_attrs`, `nl802154_pre_doit/post_doit`), family policy, PHY/interface dump/send helpers, configuration setters, scan/beacon/association operations, and optional experimental LLSEC commands. Dependencies include `cfg802154`, `rdev-ops.h`, core PAN state, generic netlink, and many driver callbacks; integration-wise this is the primary modern admin API and event channel (`scan_event`, `scan_done`, multicast groups). Risks: substantial complexity from object lookup across netns, RTNL/refcount discipline, dump-state stored in `cb->args`, and parallel legacy-vs-new netlink APIs.

## `sources/bpf-next/net/ieee802154/nl802154.h`
Public internal header for nl802154 init/exit and scan/beacon event helpers. It decouples core/driver code from the family implementation in `nl802154.c`. Study note: behavior is event-oriented rather than configuration-oriented; config commands are wired inside `nl802154.c` only.

## `sources/bpf-next/net/ieee802154/nl_policy.c`
Defines the legacy `ieee802154_policy` for generic-netlink attribute validation. It covers device/PHY identifiers, addressing fields, scan/start parameters, MAC tuning knobs, and legacy LLSEC attribute shapes. Integration role is central input sanitation for `netlink.c` + `nl-mac.c`/`nl-phy.c`. Risk: some lengths/types are hard-coded protocol assumptions; policy drift would break userspace compatibility or expose parser bugs.

## `sources/bpf-next/net/ieee802154/pan.c`
Implements PAN-association bookkeeping helpers on `wpan_dev`. Important symbols are `cfg802154_device_is_associated()`, parent/child match helpers, `cfg802154_get_free_short_addr()`, and `cfg802154_set_max_associations()`. It depends on `cfg802154` data structures and the association mutex, and integrates with nl802154 association/beacon logic by providing safe membership tests and allocator behavior. Risk/study note: the random short-address allocator loops until a free value is found and only checks current in-memory peers.

## `sources/bpf-next/net/ieee802154/rdev-ops.h`
Thin wrapper layer around `cfg802154_ops`, adding tracepoints and some capability checks before invoking driver methods. Key symbols are the `rdev_*` inline helpers for interface creation, PHY/channel/CCA/power setters, scan/beacon/association operations, and experimental LLSEC hooks. Dependencies are `core.h`, `trace.h`, and driver ops layout from `cfg802154.h`; integration-wise this is the call gateway from nl802154/control code to hardware drivers. Study note: because these are inlines, they are the best map of expected driver surface and which operations are optional vs mandatory.
