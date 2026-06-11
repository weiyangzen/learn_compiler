## `sources/bpf-next/include/uapi/linux/if_link.h`
- Purpose: primary UAPI contract for netdevice link configuration/statistics over rtnetlink and related netlink families. It mixes generic link attrs with per-link-type attribute namespaces.
- Important symbols: `rtnl_link_stats{,64}`, `rtnl_hw_stats64`, `rtnl_link_ifmap`; top-level `IFLA_*` enum; many nested attr enums for bridge, bridge port, VLAN, MACVLAN, VRF, MACSEC, XFRM, IPVLAN, NETKIT, VXLAN, GENEVE, BOND, VF/SR-IOV, XDP, stats, tun/rmnet/mctp/dsa/ovpn. `*_MAX` macros and sentinel `__*MAX` values define ABI bounds.
- Dependencies/integration: depends on `linux/types.h` and `linux/netlink.h`; consumed by rtnetlink messages, `iproute2`, drivers, BPF/XDP tooling, and userspace link-management code. `IFLA_RTA`/`IFLA_PAYLOAD` compatibility helpers are userspace-only.
- Risks: extremely ABI-sensitive; enum ordering, struct layout, endianness (`__be16` in tunnel/VXLAN ranges), and comments defining semantics matter. Several aliases/deprecated fields exist (`IFLA_TARGET_NETNSID`, `IFLA_DSA_MASTER`, legacy bridge attrs), so parsers must tolerate overlap and version skew.
- Study notes: read hierarchically: generic `IFLA_*` first, then per-kind nested attrs under `IFLA_LINKINFO`/`IFLA_INFO_*`, then stats/XDP sections. The long comments are normative behavior, not just documentation.

## `sources/bpf-next/include/uapi/linux/if_ltalk.h`
- Purpose: minimal LocalTalk interface constants.
- Important symbols: `LTALK_HLEN`, `LTALK_MTU`, `LTALK_ALEN`.
- Dependencies/integration: standalone header, likely included by LocalTalk protocol/device code and compatibility userspace.
- Risks: tiny header but values are ABI constants; any code assuming Ethernet-like sizes would be wrong.
- Study notes: mostly historical/legacy networking support.

## `sources/bpf-next/include/uapi/linux/if_macsec.h`
- Purpose: generic netlink UAPI for configuring and dumping MACsec state.
- Important symbols: family identity `MACSEC_GENL_NAME`, `MACSEC_GENL_VERSION`; cipher IDs; key length constants; nested attr enums `macsec_attrs`, `macsec_secy_attrs`, `macsec_rxsc_attrs`, `macsec_sa_attrs`, `macsec_offload_attrs`; command enum `macsec_nl_commands`; stats attr enums.
- Dependencies/integration: uses `linux/types.h`; complements `if_link.h` MACSEC link attrs by defining the control-plane API for SecY/RXSC/SA objects and offload state.
- Risks: mixed-width counters (`u32` per-SA stats vs `u64` per-SecY/RXSC/TXSC stats), XPN-only fields (`SSCI`, `SALT`, 64-bit PN) require mode-aware parsing. Generic netlink attr nesting must match enum namespaces exactly.
- Study notes: think in MACsec object graph terms: SecY -> TXSA/RXSC -> RXSA, plus stats and offload.

## `sources/bpf-next/include/uapi/linux/if_packet.h`
- Purpose: AF_PACKET socket ABI, including legacy sockaddr forms and PACKET_MMAP ring formats.
- Important symbols: `sockaddr_pkt`, `sockaddr_ll`; `PACKET_*` socket options and fanout modes; `tpacket_*` stats/headers/request structs; status bits `TP_STATUS_*`; version enum `TPACKET_V1..V3`; multicast membership `packet_mreq`; `fanout_args`.
- Dependencies/integration: uses `asm/byteorder.h`, `linux/types.h`; consumed by packet sniffers, tracers, traffic generators, and zero-copy capture code.
- Risks: layout/alignment are critical (`TPACKET_ALIGNMENT`, `TPACKET*_HDRLEN`); endianness-dependent bitfields in `fanout_args`; versioned ring headers are not interchangeable. Userspace must negotiate `PACKET_VERSION` and map structures accordingly.
- Study notes: V1/V2 are per-frame, V3 adds block descriptors and batching; status bits encode both ownership and optional metadata validity.

## `sources/bpf-next/include/uapi/linux/if_phonet.h`
- Purpose: Phonet MTU constants.
- Important symbols: `PHONET_MIN_MTU`, `PHONET_MAX_MTU`, `PHONET_DEV_MTU`.
- Dependencies/integration: standalone UAPI for Phonet-capable device/protocol code.
- Risks: unusual large max MTU (`65541`) reflects protocol length semantics, not typical netdev MTUs.
- Study notes: purely constants, no structs or ioctls.

## `sources/bpf-next/include/uapi/linux/if_plip.h`
- Purpose: PLIP tuning ioctl interface.
- Important symbols: `SIOCDEVPLIP`, `struct plipconf`, `PLIP_GET_TIMEOUT`, `PLIP_SET_TIMEOUT`.
- Dependencies/integration: depends on `linux/sockios.h`; ioctl-based configuration for parallel-line IP devices.
- Risks: ioctl ABI with `unsigned long` fields is architecture-width sensitive for compat layers; old-style private ioctl namespace.
- Study notes: legacy device control, not netlink-based.

## `sources/bpf-next/include/uapi/linux/if_ppp.h`
- Purpose: compatibility forwarding header for PPP interface UAPI.
- Important symbols: only `#include <linux/ppp-ioctl.h>`.
- Dependencies/integration: re-exports PPP ioctl definitions from another header.
- Risks: no local definitions; actual ABI is elsewhere.
- Study notes: treat this as an alias/header-indirection node.

## `sources/bpf-next/include/uapi/linux/if_pppol2tp.h`
- Purpose: PPP-over-L2TP socket address structures and socket options.
- Important symbols: `pppol2tp_addr`, `pppol2tpin6_addr`, `pppol2tpv3_addr`, `pppol2tpv3in6_addr`; `PPPOL2TP_SO_*` socket options; deprecated debug categories mapping to `L2TP_MSG_*`.
- Dependencies/integration: depends on IPv4/IPv6 socket types and `linux/l2tp.h`; used by AF_PPPOX L2TP address wrappers in `if_pppox.h`.
- Risks: v2 uses 16-bit tunnel/session IDs, v3 uses 32-bit IDs; callers must select correct sockaddr type. `pid`/`fd` semantics tie the PPP socket to an underlying UDP/IP tunnel socket.
- Study notes: this header is transport-specific plumbing underneath generic PPPoX.

## `sources/bpf-next/include/uapi/linux/if_pppox.h`
- Purpose: generic AF_PPPOX address family definitions, primarily PPPoE/PPTP/L2TP addressing and PPPoE discovery/session framing.
- Important symbols: `AF_PPPOX` fallback define; `pppoe_addr`, `pptp_addr`; `sockaddr_pppox` and protocol-specific `sockaddr_pppol2tp*`; protocol IDs `PX_PROTO_*`; PPPoE tags/header and `PADI/PADO/PADR/PADS/PADT` codes.
- Dependencies/integration: includes Ethernet, interface name, IPv4/IPv6, and PPPoL2TP headers. Serves as umbrella PPP-over-X socket ABI.
- Risks: `__packed` socketaddr layout is ABI-critical; generic union-based `sockaddr_pppox` is frozen-size and explicitly called out as unsuitable for newer protocols, hence extra dedicated sockaddr structs.
- Study notes: separate discovery-plane PPPoE tag/header definitions from control-plane AF_PPPOX sockaddr types.

## `sources/bpf-next/include/uapi/linux/if_slip.h`
- Purpose: SLIP/CSLIP/KISS mode flags and private ioctls.
- Important symbols: `SL_MODE_*`, `SL_OPT_*`, `SIOCSKEEPALIVE`, `SIOCGKEEPALIVE`, `SIOCSOUTFILL`, `SIOCGOUTFILL`, `SIOCSLEASE`, `SIOCGLEASE`.
- Dependencies/integration: relies on `SIOCDEVPRIVATE` coming from broader socket ioctl headers.
- Risks: legacy private ioctl numbering; semantics are driver-specific and not self-describing.
- Study notes: mostly historical serial-line networking control.

## `sources/bpf-next/include/uapi/linux/if_team.h`
- Purpose: auto-generated generic netlink UAPI for the team driver.
- Important symbols: `TEAM_GENL_NAME`, `TEAM_GENL_VERSION`, multicast group name, attr enums for top-level/options/ports, and command enum `TEAM_CMD_*`.
- Dependencies/integration: generated from `Documentation/netlink/specs/team.yaml`; intended for YNL-aware tooling and generic netlink clients.
- Risks: auto-generated enum order is the ABI; manual edits are explicitly forbidden. String max length `TEAM_STRING_MAX_LEN` constrains option names/data handling.
- Study notes: attribute model is list-oriented: team -> option list and port list, with change notifications on `change_event`.

## `sources/bpf-next/include/uapi/linux/if_tun.h`
- Purpose: TUN/TAP character-device ioctl ABI and packet metadata/filter definitions.
- Important symbols: `TUNSET*`/`TUNGET*` ioctls; `IFF_*` flags for `TUNSETIFF`; offload bits `TUN_F_*`; `struct tun_pi`; `struct tun_filter`; `TUN_TX_TIMESTAMP`.
- Dependencies/integration: depends on `linux/if_ether.h` and `linux/filter.h`; used by userspace virtual network backends, hypervisors, VPNs, and test harnesses.
- Risks: flag space has historical quirks (`IFF_NO_PI` and `IFF_NOFILTER` both `0x1000` in different contexts); ioctl direction macros define strict ABI. Some ioctls are endian-support or eBPF-specific and may not be available on all kernels/configs.
- Study notes: separate device-creation/config (`TUNSETIFF`, ownership, persist, queues) from data-plane metadata (`tun_pi`, vnet hdr size, offload flags).

## `sources/bpf-next/include/uapi/linux/if_tunnel.h`
- Purpose: ioctl and netlink UAPI for IP/GRE/VTI/SIT tunnel configuration plus generic tunnel flag definitions.
- Important symbols: `SIOC*TUNNEL`, GRE flag macros and testers, `struct ip_tunnel_parm`, `struct ip_tunnel_prl`, `struct ip_tunnel_6rd`; attr enums `IFLA_IPTUN_*`, `IFLA_GRE_*`, `IFLA_VTI_*`; encapsulation types `TUNNEL_ENCAP_*`; old `TUNNEL_*` flags and new `IP_TUNNEL_*_BIT` enum.
- Dependencies/integration: includes IP/IPv6/interface headers and byteorder helpers; shared by ioctl-era tunnel tooling and rtnetlink-based configuration.
- Risks: dual old/new flag encodings are easy to misuse; comments explicitly warn that old `__be16` tunnel flags are exhausted and unsuitable for widening on little-endian systems. Structs embed `struct iphdr`, so layout follows kernel IP header UAPI.
- Study notes: track three layers separately: legacy ioctl structs, rtnetlink attrs, and generic flag-bit taxonomy.

## `sources/bpf-next/include/uapi/linux/if_vlan.h`
- Purpose: VLAN ioctl UAPI.
- Important symbols: `enum vlan_ioctl_cmds`, `enum vlan_flags`, `enum vlan_name_types`, `struct vlan_ioctl_args`.
- Dependencies/integration: intended for socket ioctl use; comments note actual ioctl numbers live in `sockios.h`.
- Risks: ioctl union payload overloads meaning by command; callers must populate `u` and `vlan_qos` correctly. Older ioctl interface coexists with rtnetlink VLAN attrs from `if_link.h`.
- Study notes: mostly administrative/legacy naming and priority mapping control.

## `sources/bpf-next/include/uapi/linux/if_x25.h`
- Purpose: X.25 device interface message-type constants.
- Important symbols: `X25_IFACE_DATA`, `X25_IFACE_CONNECT`, `X25_IFACE_DISCONNECT`, `X25_IFACE_PARAMS`.
- Dependencies/integration: includes `linux/types.h`, though no structs use it here.
- Risks: very small ABI surface; semantics rely on external X.25 documentation/implementation.
- Study notes: protocol-specific framing marker values, not socket options.

## `sources/bpf-next/include/uapi/linux/if_xdp.h`
- Purpose: AF_XDP socket/UMEM/ring ABI.
- Important symbols: bind flags `XDP_SHARED_UMEM`, `XDP_COPY`, `XDP_ZEROCOPY`, `XDP_USE_NEED_WAKEUP`, `XDP_USE_SG`; socket address `sockaddr_xdp`; ring layout structs `xdp_ring_offset`, `xdp_mmap_offsets`; socket options `XDP_*`; `xdp_umem_reg`, `xdp_statistics`, `xdp_options`; `xsk_tx_metadata`; `xdp_desc`; per-descriptor bits `XDP_PKT_CONTD`, `XDP_TX_METADATA`.
- Dependencies/integration: standalone types header for AF_XDP userspace libraries and drivers; integrates with XDP program attachment defined elsewhere.
- Risks: mmap offsets and descriptor semantics are ABI-critical; multibuffer support depends on `XDP_USE_SG`/`XDP_PKT_CONTD`. TX metadata is an overlay contract between userspace and driver, so offload support is feature- and mode-dependent.
- Study notes: model it as four shared rings plus UMEM registration; zero-copy vs copy mode is a negotiated runtime property, not just a requested flag.

## `sources/bpf-next/include/uapi/linux/ife.h`
- Purpose: metadata type IDs for IFE.
- Important symbols: `IFE_METAHDRLEN`, `IFE_META_*`, `IFE_META_MAX`.
- Dependencies/integration: standalone small header, likely consumed by traffic-control/encapsulation logic.
- Risks: enum starts at `1`, with `0` absent; comment notes runtime override possibility for max metadata.
- Study notes: purely identifier namespace, no wire structs beyond header length constant.

## `sources/bpf-next/include/uapi/linux/igmp.h`
- Purpose: IGMP protocol wire-format structures and constants, including IGMPv3.
- Important symbols: `struct igmphdr`, `igmpv3_grec`, `igmpv3_report`, `igmpv3_query`; record types `IGMPV3_*`; message type constants `IGMP_HOST_*`, `IGMPV3_HOST_MEMBERSHIP_REPORT`, etc.; group address macros.
- Dependencies/integration: uses `linux/types.h` and endian bitfield handling from `asm/byteorder.h`; consumed by multicast routing/control code and packet parsers.
- Risks: bitfield layout in `igmpv3_query` is endian-sensitive; flexible arrays require careful bounds handling. Address macros use `htonl`, so caller context must respect host/network byte order.
- Study notes: distinguish wire headers from host-side membership state constants near the bottom.

## `sources/bpf-next/include/uapi/linux/iio/buffer.h`
- Purpose: Industrial I/O buffer DMABUF and ioctl interface.
- Important symbols: `IIO_BUFFER_DMABUF_CYCLIC`, `struct iio_dmabuf`, ioctls `IIO_BUFFER_GET_FD_IOCTL`, `IIO_BUFFER_DMABUF_ATTACH_IOCTL`, `...DETACH...`, `...ENQUEUE...`.
- Dependencies/integration: depends on `linux/types.h`; bridges IIO buffer devices with generic DMABUF sharing.
- Risks: `bytes_used` is a 64-bit userspace-provided contract; supported flags mask is explicit and should be validated by userspace.
- Study notes: small focused ABI: obtain buffer FD, attach/detach external DMABUF, enqueue transfers.

## `sources/bpf-next/include/uapi/linux/iio/events.h`
- Purpose: Industrial I/O event delivery ABI.
- Important symbols: `struct iio_event_data`, `IIO_GET_EVENT_FD_IOCTL`, event-code extraction macros such as `IIO_EVENT_CODE_EXTRACT_TYPE`, `...DIR`, `...CHAN_TYPE`, `...MODIFIER`.
- Dependencies/integration: depends on `linux/ioctl.h` and `linux/types.h`; paired with type enums in `iio/types.h`.
- Risks: extraction macros encode bitfield conventions rather than type-safe accessors; callers must know which event-type layout applies.
- Study notes: this header is about transport/decoding of packed event IDs, not sensor-type taxonomy.

## `sources/bpf-next/include/uapi/linux/iio/types.h`
- Purpose: enumerates IIO channel types, modifiers, event types, and event directions.
- Important symbols: `enum iio_chan_type`, `iio_modifier`, `iio_event_type`, `iio_event_direction`.
- Dependencies/integration: semantic vocabulary used by IIO sysfs, event IDs, and userspace decoding.
- Risks: enum numeric values are ABI; adding entries only at the end preserves stability. No string mapping here, so userspace typically needs parallel tables.
- Study notes: useful as the namespace backing `iio/events.h` bit extraction results.

## `sources/bpf-next/include/uapi/linux/ila.h`
- Purpose: generic netlink UAPI for Identifier Locator Addressing (ILA).
- Important symbols: `ILA_GENL_NAME`, `ILA_GENL_VERSION`; attrs `ILA_ATTR_*`; commands `ILA_CMD_*`; direction bits `ILA_DIR_*`; checksum modes, address types, hook types.
- Dependencies/integration: standalone generic netlink API for ILA mapping and behavior configuration.
- Risks: several attrs are plain integers whose meaning depends on enum namespaces (`CSUM_MODE`, `IDENT_TYPE`, `HOOK_TYPE`); no structs, so correct attr typing/nesting is entirely message-driven.
- Study notes: conceptual model is mapping locator/identifier tuples to routing hooks with checksum adjustment policy.

## `sources/bpf-next/include/uapi/linux/in.h`
- Purpose: core IPv4 UAPI: protocol numbers, socket options, multicast membership structs, `sockaddr_in`, address-class macros.
- Important symbols: `IPPROTO_*` enum; `struct in_addr`; socket option constants `IP_*`, `MCAST_*`; multicast structs `ip_mreq`, `ip_mreqn`, `ip_msfilter`, `group_req`, `group_source_req`, `group_filter`; `in_pktinfo`; `sockaddr_in`; class/address macros like `IN_MULTICAST`, `INADDR_*`.
- Dependencies/integration: depends on libc-compat guards and `linux/socket.h`; shared across virtually all IPv4 socket consumers.
- Risks: many definitions are conditionally emitted via `__UAPI_DEF_*` to avoid libc clashes; flexible-array unions in filters need careful size macros. Socket option numbers are ABI-stable and heavily overloaded.
- Study notes: separate three domains: protocol/address constants, multicast request structs, and generic socket option IDs.

## `sources/bpf-next/include/uapi/linux/in6.h`
- Purpose: IPv6 counterpart to `in.h`: address/socket structs, flow label API, protocol/socket option constants.
- Important symbols: `struct in6_addr`, `sockaddr_in6`, `ipv6_mreq`, `in6_flowlabel_req`; flowlabel constants; extension-header protocol constants; many `IPV6_*` socket options and PMTU values.
- Dependencies/integration: depends on `linux/libc-compat.h`; used by all IPv6-capable socket code.
- Risks: conditional `__UAPI_DEF_*` emission again matters for libc interop. `sockaddr_in6.sin6_flowinfo` is network byte order while some masks are host byte order, explicitly noted in comments.
- Study notes: treat RFC2292 legacy options and RFC3542 advanced API options as separate generations coexisting in one header.

## `sources/bpf-next/include/uapi/linux/in_route.h`
- Purpose: IPv4 route/cache flag aliases and helpers.
- Important symbols: `RTCF_*` flags, `RTCF_NAT`, `RT_TOS(tos)`.
- Dependencies/integration: assumes `RTNH_F_*`, `RTM_F_NOPMTUDISC`, and `IPTOS_TOS_MASK` are provided by includers.
- Risks: this header is thin and partially obsolete; some flags are marked unused/deprecated. Inclusion order matters because dependent macros are not declared here.
- Study notes: mostly compatibility glue between older IPv4 routing code and newer rtnetlink flag naming.

## `sources/bpf-next/include/uapi/linux/inet_diag.h`
- Purpose: netlink/socket-diagnostic UAPI for querying inet sockets and optional protocol-specific stats.
- Important symbols: socket ID `inet_diag_sockid`; request structs `inet_diag_req`, `inet_diag_req_v2`, `inet_diag_req_raw`; bytecode filter structs/enums; response `inet_diag_msg`; extension enums `INET_DIAG_*`; extra info structs `inet_diag_meminfo`, `inet_diag_sockopt`, `tcpvegas_info`, `tcp_dctcp_info`, `tcp_bbr_info`, `tcp_cc_info`.
- Dependencies/integration: uses netlink sock_diag infrastructure; shared by tools like `ss` and diagnostic agents.
- Risks: legacy `inet_diag_req` and newer v2 coexist; `idiag_ext` is only 8 bits, so some extensions are response-only or requested via aliasing. Bytecode filters are custom and forward-jump based, so malformed programs are easy to misbuild.
- Study notes: understand it as three layers: query key, optional kernel-side filtering, extension-specific payloads.

## `sources/bpf-next/include/uapi/linux/inotify.h`
- Purpose: inode-based filesystem notification ABI.
- Important symbols: `struct inotify_event`; watch/event bits `IN_*`; helper masks `IN_CLOSE`, `IN_MOVE`, `IN_ALL_EVENTS`; `IN_CLOEXEC`, `IN_NONBLOCK`; `INOTIFY_IOC_SETNEXTWD`.
- Dependencies/integration: depends on `linux/fcntl.h` and `linux/types.h`; read format used by inotify file descriptors.
- Risks: `name[]` is variable-length and only meaningful for directory watches/events carrying child names; `cookie` pairs rename events. Masks mix watch criteria, returned flags, and init flags, so callers must separate contexts.
- Study notes: event stream is append-only record format; userland parsers must walk by `sizeof(struct inotify_event)+len`.

## `sources/bpf-next/include/uapi/linux/input-event-codes.h`
- Purpose: giant constant table of Linux input event types/codes/properties intended for both C and devicetree inclusion.
- Important symbols: `INPUT_PROP_*`, `EV_*`, `SYN_*`, huge `KEY_*`/`BTN_*` namespace, `REL_*`, `ABS_*`, `SW_*`, `MSC_*`, `LED_*`, `REP_*`, `SND_*`, plus min/max/count macros.
- Dependencies/integration: intentionally only comments and `#define`s; included by kernel/userspace and device tree sources.
- Risks: cannot add enums/structs here because DTS includes it. Numeric assignments are core ABI for `/dev/input/event*`, udev modaliases, libinput, etc.
- Study notes: alias defines (`KEY_HANGUEL`, `BTN_A`, `KEY_SCREENLOCK`) matter for compatibility; reserved holes are documented and significant.

## `sources/bpf-next/include/uapi/linux/input.h`
- Purpose: main evdev/input UAPI: event struct, ioctls, IDs, absolute axis info, keymap entries, force-feedback structures.
- Important symbols: `struct input_event`, `input_id`, `input_absinfo`, `input_keymap_entry`, `input_mask`; `EVIOC*` ioctl family; bus IDs; MT tool IDs; force-feedback structs `ff_*` and constants `FF_*`.
- Dependencies/integration: includes libc headers for userspace and `input-event-codes.h` for code namespaces. Shared by evdev devices, libevdev, X/Wayland stacks, FF applications.
- Risks: timestamp layout in `input_event` depends on word size/time64 mode; ioctl payload layouts are fixed. FF unions and effect IDs are stateful kernel-managed objects.
- Study notes: organize around three APIs: event read format, device introspection/config ioctls, and force-feedback upload/playback.

## `sources/bpf-next/include/uapi/linux/io_uring.h`
- Purpose: master UAPI for `io_uring`: SQE/CQE layouts, setup/enter/register flags, opcode registry, ring mmap offsets, registered resources, provided buffers, NAPI, restrictions, wait args, socket uring cmds, and query hooks.
- Important symbols: `struct io_uring_sqe`, `io_uring_cqe`, `io_uring_params`, ring offset structs; `enum io_uring_op`; `IOSQE_*`, `IORING_SETUP_*`, `IORING_FEAT_*`, `IORING_ENTER_*`; register op enum `io_uring_register_op`; many auxiliary structs for resources, probes, restrictions, pbuf rings, NAPI, wait, sync cancel, socket commands.
- Dependencies/integration: includes `linux/fs.h`, `linux/types.h`, `linux/time_types.h`, and nested headers `io_uring/zcrx.h`; shared with liburing and any userspace runtime directly speaking the syscall ABI.
- Risks: this is extremely layout-sensitive. `SQE128`/`CQE32`/mixed modes change structure interpretation; unions overload fields by opcode; some op flags live in nonobvious members (`poll add` flags in `len`, recv/send flags in `ioprio`). Version skew can silently break feature assumptions.
- Study notes: best studied in layers: ring memory model, SQE field multiplexing by opcode, completion semantics/flags, then registration/query subsystems.

## `sources/bpf-next/include/uapi/linux/io_uring/bpf_filter.h`
- Purpose: UAPI for attaching BPF filters to io_uring operations.
- Important symbols: `struct io_uring_bpf_ctx`, filter flags `IO_URING_BPF_FILTER_DENY_REST`, `...SZ_STRICT`, `struct io_uring_bpf_filter`, wrapper `struct io_uring_bpf`, command `IO_URING_BPF_CMD_FILTER`.
- Dependencies/integration: depends on `linux/types.h`; intended to be passed through `IORING_REGISTER_BPF_FILTER`-related control paths defined in `io_uring.h`.
- Risks: context PDU size is opcode-specific and version-sensitive; strict-size flag exists to prevent silent kernel/userspace disagreement. Filter bytecode is passed as raw pointer/length.
- Study notes: security/policy layer over SQE submission, not a general BPF hook API.

## `sources/bpf-next/include/uapi/linux/io_uring/mock_file.h`
- Purpose: mock-file/testing UAPI for io_uring.
- Important symbols: feature enum `IORING_MOCK_FEAT_*`, `struct io_uring_mock_probe`, create flags `IORING_MOCK_CREATE_F_*`, `struct io_uring_mock_create`, manager commands `IORING_MOCK_MGR_CMD_*`, copy command IDs.
- Dependencies/integration: uses only `linux/types.h`; likely paired with a test/mock file backend in kernel or selftests.
- Risks: no SPDX or comments beyond minimal names; semantics are sparse and clearly not a mainstream stable external interface yet.
- Study notes: read as test instrumentation ABI: probe capabilities, create mock fd, invoke mock-specific commands.

## `sources/bpf-next/include/uapi/linux/io_uring/query.h`
- Purpose: structured query interface for introspecting io_uring capabilities.
- Important symbols: `struct io_uring_query_hdr`; query op enum `IO_URING_QUERY_*`; payload structs `io_uring_query_opcode`, `io_uring_query_zcrx`, `io_uring_query_scq`.
- Dependencies/integration: depends on `linux/types.h`; referenced by `IORING_REGISTER_QUERY` in `io_uring.h`.
- Risks: new 2026 API surface; callers must chain/size entries using `next_entry` and `size` correctly. Some queries do not require an existing ring, others likely do.
- Study notes: unlike `io_uring_probe`, this aims to describe broader capability spaces, not just SQE opcode availability.

## `sources/bpf-next/include/uapi/linux/io_uring/zcrx.h`
- Purpose: zero-copy receive extension ABI for io_uring.
- Important symbols: refill/completion entries `io_uring_zcrx_rqe`, `...cqe`; area encoding macros `IORING_ZCRX_AREA_SHIFT/MASK`; `io_uring_zcrx_offsets`; area registration `io_uring_zcrx_area_reg`; interface queue registration `io_uring_zcrx_ifq_reg`; control enum `zcrx_ctrl_op` and `zcrx_ctrl`.
- Dependencies/integration: used by `io_uring.h` setup/register/query paths and memory-region support.
- Risks: offset upper bits encode area ID; callers must mask correctly. Registration supports import/nodev modes and dmabuf-backed areas, so behavior differs substantially by flags and kernel support.
- Study notes: conceptual pieces are memory areas, refill queue, NIC RX queue binding, and control/export operations.

## `sources/bpf-next/include/uapi/linux/ioam6.h`
- Purpose: IPv6 IOAM wire-format header definitions.
- Important symbols: unavailable/default ID constants; `struct ioam6_hdr`; `struct ioam6_trace_hdr` with endian-specific bitfields and `IOAM6_TRACE_DATA_SIZE_MAX`.
- Dependencies/integration: depends on byteorder and fixed-width types; paired with generic netlink and iptunnel IOAM headers below.
- Risks: packed bitfields are highly endian-sensitive; type bits inside the trace header are exposed both as `__be32` and per-bit struct fields. Any parser/generator must match exact wire format.
- Study notes: this is dataplane format, not configuration API.

## `sources/bpf-next/include/uapi/linux/ioam6_genl.h`
- Purpose: generic netlink control/event API for IPv6 IOAM namespaces and schemas.
- Important symbols: family metadata `IOAM6_GENL_NAME`, `IOAM6_GENL_VERSION`; attr enums for namespace/schema data; `IOAM6_MAX_SCHEMA_DATA_LEN`; command enum `IOAM6_CMD_*`; event group name and event attr/type enums.
- Dependencies/integration: control-plane companion to `ioam6.h`; likely used to manage IOAM namespaces/schemas and receive trace events.
- Risks: binary schema payload is size-limited but otherwise opaque here. Events reuse netlink attrs with no structs, so attr typing and nesting discipline matters.
- Study notes: separate management ops (add/del/dump/set-schema) from runtime event notifications.

## `sources/bpf-next/include/uapi/linux/ioam6_iptunnel.h`
- Purpose: lightweight tunnel attribute namespace for injecting IPv6 IOAM.
- Important symbols: mode enum `IOAM6_IPTUNNEL_MODE_*`; attr enum `IOAM6_IPTUNNEL_*`; insertion frequency bounds `IOAM6_IPTUNNEL_FREQ_MIN/MAX`.
- Dependencies/integration: uses `struct in6_addr` and `struct ioam6_trace_hdr` indirectly by documented payload type; likely nested in route/lwtunnel netlink config.
- Risks: frequency is expressed as “k over n” with wide numeric range, so validation matters. `DST`/`SRC` are only meaningful for certain modes.
- Study notes: this is a small policy/config header sitting above the on-wire IOAM trace format.

## `sources/bpf-next/include/uapi/linux/ioctl.h`
- Purpose: thin UAPI wrapper around architecture-specific ioctl encoding.
- Important symbols: only `#include <asm/ioctl.h>`.
- Dependencies/integration: central include point for `_IO*` macros used throughout other headers.
- Risks: actual ioctl encoding details are architecture-defined elsewhere.
- Study notes: pure indirection/normalization header.
