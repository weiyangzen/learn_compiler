## `sources/bpf-next/net/ieee802154/socket.c`
- Purpose: implements the PF_IEEE802154 socket family for 802.15.4, covering `SOCK_RAW` frame access and `SOCK_DGRAM` MAC-data sockets, plus packet receive demux and module registration.
- Important symbols: `ieee802154_get_dev()` resolves devices by long/short 802.15.4 address; `ieee802154_create()` allocates sockets and selects `ieee802154_raw_prot` or `ieee802154_dgram_prot`; `ieee802154_rcv()` is the packet-type receive hook; `ieee802154_raw_deliver()` and `ieee802154_dgram_deliver()` fan packets out to bound sockets.
- RAW path: global `raw_head`/`raw_lock`; `raw_sendmsg()` transmits full payload directly as `ETH_P_IEEE802154`; `raw_bind()` only pins `sk_bound_dev_if`; `raw_recvmsg()` copies queued skbs unchanged.
- DGRAM path: `struct dgram_sock` stores source/destination addresses and per-socket flags like `want_ack`, `want_lqi`, `secen`, `seclevel`; `dgram_sendmsg()` constructs MAC headers via `wpan_dev_hard_header()` and annotates `ieee802154_mac_cb`; `dgram_recvmsg()` can return source sockaddr and optional LQI control message.
- Configuration/capability behavior: `SOCK_RAW` creation requires `CAP_NET_RAW`; security-related sockopts `WPAN_SECURITY` and `WPAN_SECURITY_LEVEL` require `CAP_NET_ADMIN` or `CAP_NET_RAW`; sockets only work in `init_net` because `ieee802154_create()` rejects other net namespaces.
- Dependencies: Linux socket core (`sock_alloc_send_skb`, `sock_queue_rcv_skb`), netdevice layer, 802.15.4 helpers from `af_ieee802154.h`/`ieee802154_netdev.h`, packet-type receive registration, and generic proto/proto_ops interfaces.
- Integration role: this is the user/kernel boundary for 802.15.4 networking and the ingress distribution point for received `ETH_P_IEEE802154` skbs.
- Risks: namespace restriction is explicit and easy to miss; receive matching for DGRAM is based on device source identity rather than richer endpoint state; raw delivery clones per socket under global read lock, so fanout cost scales with socket count; some functionality is stubbed or limited (`raw_connect()` unsupported, `FIXME: autobind`, socket options for RAW unsupported).
- Study notes: trace the lifecycle through `ieee802154_create() -> proto.hash/init -> sendmsg/recvmsg`, then compare RAW vs DGRAM header handling and option semantics.

## `sources/bpf-next/net/ieee802154/sysfs.c`
- Purpose: defines the sysfs class for `wpan_phy` devices and exposes minimal per-phy attributes plus PM suspend/resume hooks.
- Important symbols: `dev_to_rdev()` converts `struct device` to `cfg802154_registered_device`; `SHOW_FMT(index, ...)` exposes `wpan_phy_idx`; `name_show()` exports `dev_name(&wpan_phy->dev)`; `wpan_phy_release()` frees the registered device through `cfg802154_dev_free()`.
- Configuration: `CONFIG_PM_SLEEP` gates `wpan_phy_suspend()`/`wpan_phy_resume()` and `SIMPLE_DEV_PM_OPS`; without it, `.pm` is `NULL`.
- Dependencies: cfg802154 core types, `rdev_suspend()`/`rdev_resume()` from internal ops glue, device model class registration, rtnl locking for PM transitions.
- Integration role: provides the `/sys/class/ieee802154/...` class view for PHY devices and ties device lifetime to cfg802154 allocation/free logic.
- Risks: only two read-only attributes are exported here; more operational state must come from elsewhere. PM callbacks are conditional on driver ops presence and execute under `rtnl_lock()`, so suspend/resume paths depend on lower-layer correctness.
- Study notes: pair this with cfg802154 registration code to see when `wpan_phy.dev` is instantiated and how sysfs naming aligns with netlink/driver-visible PHY identifiers.

## `sources/bpf-next/net/ieee802154/sysfs.h`
- Purpose: small public interface for the ieee802154 sysfs class.
- Important symbols: `wpan_phy_sysfs_init()`, `wpan_phy_sysfs_exit()`, and exported `wpan_phy_class`.
- Dependencies: consumers need the Linux device class type but implementation lives in `sysfs.c`.
- Integration role: lets the rest of the ieee802154 subsystem register/unregister the sysfs class without including internal implementation details.
- Risks: none in the header itself; ABI surface is just init/exit plus class symbol visibility.
- Study notes: useful as the entrypoint map when locating subsystem init order.

## `sources/bpf-next/net/ieee802154/trace.c`
- Purpose: compilation unit that instantiates cfg802154 tracepoints.
- Important symbols: `CREATE_TRACE_POINTS` before including `"trace.h"` causes actual tracepoint definitions to be emitted; `__CHECKER__` guard avoids sparse/checker issues.
- Dependencies: Linux tracepoint infrastructure and the generated declarations/macros in `trace.h`.
- Integration role: ensures there is exactly one object file providing the tracepoint definitions referenced across the subsystem.
- Risks: classic tracepoint pattern; duplicate `CREATE_TRACE_POINTS` elsewhere would break builds/linkage.
- Study notes: all interesting event schemas are in `trace.h`; this file is only the instantiation hook.

## `sources/bpf-next/net/ieee802154/trace.h`
- Purpose: defines trace events for cfg802154/rdev operations around PHY, WPAN device, scanning, channel/power/security-related configuration, and return codes.
- Important symbols: reusable field/print macros `WPAN_PHY_*`, `WPAN_DEV_*`, `WPAN_CCA_*`; event classes `wpan_phy_only_evt`, `802154_le16_template`, `802154_wdev_template`; concrete `TRACE_EVENT`s like `802154_rdev_add_virtual_intf`, `802154_rdev_set_channel`, `802154_rdev_trigger_scan`, `802154_rdev_associate`, `802154_rdev_return_int`.
- Dependencies: `tracepoint.h`, `cfg802154.h`, and trace include machinery via `TRACE_INCLUDE_PATH .` / `TRACE_INCLUDE_FILE trace`.
- Integration role: provides observability for cfg802154 driver op entry/argument capture and outcome logging, likely used by wrappers in rdev operation code.
- Risks: printed fields are mostly scalar snapshots; if higher-level semantics change, trace compatibility expectations matter. Event names starting with `802154_...` are unusual but valid in kernel trace macros.
- Study notes: the trace schema shows which driver operations the subsystem considers important enough to instrument; it is a good map of cfg802154 control-plane operations even without reading the callers.

## `sources/bpf-next/net/ife/Kconfig`
- Purpose: Kconfig switch for the IFE subsystem.
- Important symbols/configuration: `menuconfig NET_IFE`, `tristate`, default `n`; module name documented as `ife`.
- Dependencies: none expressed here beyond general networking build integration.
- Integration role: gates compilation of the IFE encapsulation protocol implementation.
- Risks: feature is opt-in and may be absent in many builds; downstream code should not assume presence.
- Study notes: the help text ties the implementation to the ForCES Inter-FE LFB concept and the netdev01 classifier/action paper.

## `sources/bpf-next/net/ife/Makefile`
- Purpose: build glue for the IFE subsystem.
- Important symbols/configuration: `obj-$(CONFIG_NET_IFE) += ife.o`.
- Dependencies: controlled solely by `CONFIG_NET_IFE`.
- Integration role: compiles the single `ife.c` object into the networking build or module.
- Risks: none beyond config gating.
- Study notes: confirms the subsystem is a single-object implementation in this subset.

## `sources/bpf-next/net/ife/ife.c`
- Purpose: provides encoding/decoding helpers for IFE metadata headers and TLV metadata records around packet payloads.
- Important symbols: `struct ifeheadr` stores `metalen`; `ife_encode()` prepends outer Ethernet header copy plus IFE metadata header; `ife_decode()` validates/pulls the metadata wrapper and returns TLV area; `ife_tlv_meta_encode()`, `ife_tlv_meta_decode()`, and `ife_tlv_meta_next()` manipulate metadata TLVs; `__ife_tlv_meta_valid()` enforces length/alignment bounds.
- Dependencies: skb headroom manipulation (`skb_cow_head`, `__skb_push`, `__skb_pull`), device hard-header length, netlink attribute alignment helpers like `NLA_HDRLEN`/`nla_total_size`.
- Integration role: this is a utility library exported with `EXPORT_SYMBOL_GPL`, intended for other traffic-control or encapsulation code to build/parse IFE packets.
- Binary/protocol details: metadata length includes `IFE_METAHDRLEN`; TLV header is packed as `type` + `len` in network order; payload data starts after a 4-byte TLV header.
- Risks: the implementation assumes `skb->dev` and `hard_header_len` are meaningful; `ife_decode()` trusts `metalen` after bounded pulls but callers still need to respect returned limits; `ife_tlv_meta_encode()` expects caller-provided network-order semantics for payload contents.
- Study notes: read `ife_encode()` and `ife_decode()` together to understand the wire layout, then use the TLV helpers to see how metadata is iterated safely.

## `sources/bpf-next/net/ipv4/Kconfig`
- Purpose: main IPv4 feature configuration file covering routing, multicast, tunneling, IPsec transforms, diagnostics, TCP congestion control, and related protocol options.
- Important configuration blocks: `IP_MULTICAST`, `IP_ADVANCED_ROUTER`, `IP_MULTIPLE_TABLES`, `NET_IPIP`, `NET_IPGRE*`, `IP_MROUTE*`, `INET_AH`, `INET_ESP*`, `INET_IPCOMP`, `INET_DIAG*`, `TCP_CONG_ADVANCED`, congestion-control selections, `TCP_AO`, `TCP_MD5SIG`.
- Dependencies/selects: many symbols select shared infrastructure (`INET_TUNNEL`, `NET_IP_TUNNEL`, `FIB_RULES`, `XFRM_*`, `DST_CACHE`, `GRO_CELLS`, `NET_SOCK_MSG`, `STREAM_PARSER`), which explains object selection in `net/ipv4/Makefile`.
- Integration role: this file is the top-level policy surface controlling which IPv4 subsystems and protocol handlers are built, modularized, or exposed as defaults.
- Risks: defaults matter operationally, especially `DEFAULT_TCP_CONG`, `INET_DIAG`, and security/tunnel feature toggles; a lot of runtime behavior is gated indirectly by selects rather than obvious direct dependencies.
- Study notes: when reading C files below, cross-check their `CONFIG_...` guards and `obj-$(CONFIG_...)` lines against this file to understand whether code is always built, conditionally built-in, or modular.

## `sources/bpf-next/net/ipv4/Makefile`
- Purpose: object composition for the IPv4 stack.
- Important symbols/configuration: core always-built objects include `af_inet.o`, `tcp*.o`, `udp*.o`, `arp.o`, routing/FIB pieces, `ping.o`, `netlink.o`, `nexthop.o`; conditional objects are tied to Kconfig symbols like `CONFIG_NET_IPIP`, `CONFIG_INET_AH`, `CONFIG_TCP_CONG_BBR`, `CONFIG_BPF_SYSCALL`, `CONFIG_TCP_AO`, etc.
- Dependencies: mirrors the feature graph from `net/ipv4/Kconfig`; also shows composite objects `gre-y`, `fou-y`, `udp_tunnel-y`.
- Integration role: reveals which implementation files belong to the always-on IPv4 base and which are plugin-like features.
- ABI/build notes: `bpf_tcp_ca.o` only builds under `CONFIG_BPF_JIT=y` and `CONFIG_BPF_SYSCALL`; `cipso_ipv4.o` depends on `CONFIG_NETLABEL`.
- Risks: build inclusion can hide code paths during auditing; some capabilities exist only in certain config combinations.
- Study notes: this is the fastest map for locating where an IPv4 feature lives physically.

## `sources/bpf-next/net/ipv4/af_inet.c`
- Purpose: core PF_INET socket-family implementation: socket creation, bind/connect/listen/accept/release paths, proto-switch registration, IPv4 offload registration, per-net defaults, MIB setup, and family initialization.
- Important symbols: `inet_create()` selects an `inet_protosw` from `inetsw`; `inet_bind()`/`__inet_bind()` implement generic IPv4 binding with BPF hooks and capability checks; `inet_dgram_connect()` and `__inet_stream_connect()` provide generic datagram/stream connect flows; `inet_release()`, `inet_accept()`, `inet_getname()`, `inet_sendmsg()`, `inet_recvmsg()`, `inet_shutdown()` are the top-level socket ops; `inet_register_protosw()` allows protocol registration after the permanent table.
- Proto tables/ops: permanent `inetsw_array` entries map TCP stream, UDP datagram, ICMP ping datagram-like raw ops, and wildcard raw IP to `inet_stream_ops`, `inet_dgram_ops`, or `inet_sockraw_ops`.
- Dependencies: massive integration point across TCP/UDP/raw/ping, routing, XFRM, IGMP, GRO/GSO offloads, pernet infrastructure, BPF cgroup/socket hooks, procfs, memory cgroups, and protocol registration (`inet_add_protocol`, `sock_register`, `proto_register`).
- Offload role: `inet_gso_segment()`, `inet_gro_receive()`, and `inet_gro_complete()` are shared IPv4 packet offload helpers; `ipv4_offload_init()` registers UDP/TCP/IPIP offloads and the `ETH_P_IP` packet offload.
- Initialization role: `inet_init()` registers core protocols and protos, initializes ARP/IP/TCP/UDP/raw/ping/ICMP, per-net defaults, procfs, fragmentation, tunnel core, and packet receive hooks. It is the bootstrapping center of the IPv4 stack in this subset.
- Risks: this file mixes policy and plumbing, so subtle state transitions matter. Examples: autobind side effects in send/connect paths, BPF hook ordering before/after bind, socket-state transitions in `__inet_stream_connect()`, and permanent-vs-nonpermanent protocol registration semantics.
- Study notes: start with `inet_create()` and `inetsw_array` to understand dispatch, then read the generic bind/connect/send/recv helpers, then the bottom-half init code to see how PF_INET becomes operational.

## `sources/bpf-next/net/ipv4/ah4.c`
- Purpose: IPv4 IPsec AH transform implementation, including outbound/inbound authentication processing, state initialization, ICMP error handling, and xfrm protocol/type registration.
- Important symbols: `ah_output()` and `ah_input()` compute/verify AH ICVs over packet scatterlists; async completions are handled by `ah_output_done()` and `ah_input_done()`; `ah_init_state()` allocates `struct ah_data`, binds the auth algorithm, validates trunc/full ICV lengths, and sets `x->props.header_len`; `ah4_err()` handles PMTU/redirect feedback; `ah_type` and `ah4_protocol` register AH with xfrm.
- Dependencies: xfrm core, IPv4 headers/options handling, crypto ahash API, scatterlists, replay/ESN state in `XFRM_SKB_CB`, ICMP and routing helpers.
- Protocol details: mutable IPv4 fields are zeroed or sanitized with `ip_clear_mutable_options()` before authentication; ESN support appends high sequence number words into the hash input; output sets `ah->hdrlen`, `spi`, and `seq_no`.
- Integration role: this is the actual AH algorithm glue for AF_INET xfrm state and inbound/outbound packet pipelines.
- Risks: many temporary buffers are manually packed into one allocation (`ah_alloc_tmp()`); correctness depends on header mutation/restoration symmetry; async crypto paths must preserve skb state through callbacks; option sanitization is security-critical.
- Study notes: compare `ah_output()` vs `ah_input()` to see exact authenticated bytes and how skb layout is adjusted before and after AH processing.

## `sources/bpf-next/net/ipv4/arp.c`
- Purpose: full IPv4 ARP subsystem: neighbor table definition, ARP request/reply generation and receive processing, proxy ARP, gratuitous ARP handling, ioctl API, `/proc/net/arp`, and device-event integration.
- Important symbols: global `arp_tbl` defines neighbor-table behavior and tuning defaults; `arp_create()`/`arp_xmit()` build and transmit ARP frames; `arp_process()` is the main receive-side state machine; `arp_solicit()` drives neighbor probing; `arp_ioctl()` supports `SIOCSARP`/`SIOCGARP`/`SIOCDARP`; `arp_init()` registers packet handler, proc hooks, sysctl, and netdevice notifier.
- Dependencies: generic neighbor cache, IPv4 routing/address classification, netfilter ARP hooks, per-net procfs, sysctl, and many link-layer variants (Ethernet, FDDI, AX.25, NETROM, IEEE1394, IPGRE, InfiniBand).
- Integration role: ARP is both a protocol handler (`ETH_P_ARP` packet type) and a specialization of the generic neighbour subsystem for AF_INET.
- Behavior/configuration notes: request/reply behavior depends heavily on per-device knobs such as `ARP_IGNORE`, `ARP_ACCEPT`, `ARPFILTER`, `PROXY_ARP`, `PROXY_ARP_PVLAN`, `DROP_GRATUITOUS_ARP`, `ARP_EVICT_NOCARRIER`; proxy and private-VLAN logic are explicit in `arp_fwd_proxy()` and `arp_fwd_pvlan()`.
- Risks: receive policy is intricate and dependent on routing results plus per-interface sysctls; unsolicited/GARP handling and proxy behavior can materially affect security and L2/L3 reachability; hardware-type compatibility exceptions are scattered across send/receive/ioctl code.
- Study notes: `arp_process()` is the core to read slowly; it shows exactly when entries are learned, when replies are generated, and how local/proxy/forwarding paths differ.

## `sources/bpf-next/net/ipv4/bpf_tcp_ca.c`
- Purpose: enables BPF `struct_ops` implementations of `tcp_congestion_ops`, including verifier policy, kfunc exposure, registration/update hooks, and stub CFI-compatible ops.
- Important symbols: `bpf_tcp_ca_init()` resolves BTF IDs for `sock`, `tcp_sock`, and `tcp_congestion_ops`; `bpf_tcp_ca_is_valid_access()` and `bpf_tcp_ca_btf_struct_access()` restrict allowed context/member access; `bpf_tcp_ca_get_func_proto()` whitelists helper functions depending on the attached congestion-op method; `bpf_tcp_congestion_ops` is the registered `bpf_struct_ops`.
- Exposed helpers/kfuncs: custom helper `bpf_tcp_send_ack`; sock storage get/delete; restricted `setsockopt`/`getsockopt`; coarse ktime; kfunc set includes `tcp_reno_ssthresh`, `tcp_reno_cong_avoid`, `tcp_reno_undo_cwnd`, `tcp_slow_start`, `tcp_cong_avoid_ai`.
- Registration flow: `bpf_tcp_ca_reg()`/`unreg()`/`update()` call into TCP congestion-control registration APIs; `bpf_tcp_ca_validate()` delegates to `tcp_validate_congestion_control()`.
- Stub ops: `__bpf_ops_tcp_congestion_ops` provides no-op/default C stubs for every supported callback so CFI and indirect call expectations are satisfied.
- Dependencies: BPF verifier/BTF infrastructure, TCP congestion-control core, socket local storage, and late init registration via `late_initcall`.
- Risks: writable access is intentionally narrow and method-sensitive; helper availability differs for `release()` to avoid resource allocation during teardown; BTF field offsets are used directly, so struct layout drift matters.
- Study notes: this file is mostly policy, not algorithm logic. Read it as “what a BPF TCP CC program is allowed to see and do,” then map those permissions to `struct tcp_congestion_ops`.

## `sources/bpf-next/net/ipv4/cipso_ipv4.c`
- Purpose: implements CIPSO v4 labeled-IP option support for IPv4, including DOI registry, label-mapping cache, category/level translations, option generation/parsing/validation, and attachment/removal on sockets, request sockets, and skbs.
- Important symbols: DOI management via `cipso_v4_doi_add()`, `cipso_v4_doi_remove()`, `cipso_v4_doi_getdef()`; cache via `cipso_v4_cache_init()`, `cipso_v4_cache_check()`, `cipso_v4_cache_add()`, `cipso_v4_cache_invalidate()`; option/tag processing via `cipso_v4_genopt()`, `cipso_v4_getattr()`, `cipso_v4_validate()`, `cipso_v4_optptr()`; socket/skb attachment via `cipso_v4_sock_setattr()`, `cipso_v4_req_setattr()`, `cipso_v4_skbuff_setattr()`, plus matching delete helpers.
- Supported tag types: restricted bitmap (`CIPSO_V4_TAG_RBITMAP`), enumerated, ranged, and a local non-standard tag; mapping functions convert between host MLS data and on-wire encodings in both directions.
- Configuration/runtime knobs: global cache controls `cipso_v4_cache_enabled`, `cipso_v4_cache_bucketsize`; restricted-bitmap behavior knobs `cipso_v4_rbm_optfmt` and `cipso_v4_rbm_strictvalid`.
- Dependencies: NetLabel LSM security attributes and category maps, IPv4 option machinery (`ip_options_rcu`/`IPCB(skb)->opt`), RCU DOI list handling, auditing, ICMP error generation, and skb/header manipulation.
- Integration role: this is the NetLabel/CIPSO protocol engine for IPv4, sitting between LSM security labels and IPv4 IP-option encoding/parsing.
- Risks: correctness depends on subtle option-length/padding math; DOI/tag validation is security-sensitive; local tag acceptance is restricted to loopback and non-userspace paths; the DOI list uses a simple linear list, explicitly noted as potentially poor if DOI count grows.
- Study notes: split the file mentally into four layers: cache, DOI registry, level/category translators, and socket/skb option plumbing. The translators are the core protocol logic.

## `sources/bpf-next/net/ipv4/datagram.c`
- Purpose: shared IPv4 datagram connect and route-cache maintenance helpers used by UDP/RAW-style sockets.
- Important symbols: `__ip4_datagram_connect()` resolves destination route, validates broadcast permission, updates bound/local/peer addresses and ports, sets `TCP_ESTABLISHED` for connected datagram semantics, seeds tx hash and `inet_id`, and installs `sk_dst`; `ip4_datagram_connect()` is the locked wrapper; `ip4_datagram_release_cb()` refreshes an obsolete cached route without assuming the send path holds the socket lock.
- Dependencies: IPv4 routing (`ip_route_connect`, `ip_route_output_flow`), multicast address selection, `reuseport_has_conns_set()`, socket destination cache, and inet socket state fields.
- Integration role: provides common connect logic reused below transport-specific send/receive implementations instead of duplicating route/address setup in each datagram protocol.
- Risks: datagram sockets are marked `TCP_ESTABLISHED` once connected, which is normal in kernel internals but easy to misread; multicast uses `mc_index`/`mc_addr` overrides; release callback must use `sk_dst_set()` because UDP transmit can race on `sk_dst_cache`.
- Study notes: pair this with `inet_dgram_connect()` in `af_inet.c` to see where generic PF_INET logic hands off to IPv4-specific route/address binding.
