## `sources/bpf-next/include/net/nexthop.h`
- Purpose: core in-kernel API for IPv4/IPv6/FDB nexthop objects, groups, resilient groups, notifier payloads, and lookup/selection helpers.
- Important symbols: `struct nh_config` is the netlink/config input shape; `struct nh_info` is a resolved single nexthop; `struct nh_group`, `struct nh_grp_entry`, `struct nh_res_table` model multipath and resilient hashing; `struct nexthop` is the refcounted top-level object. Inline helpers such as `nexthop_get/put`, `nexthop_is_fdb`, `nexthop_fib_nhc`, `nexthop_get_nhc_lookup`, `nexthop_path_fib6_result` are the main read-side API.
- Dependencies: tightly coupled to FIB internals (`fib_nh_common`, `fib_info`, `fib6_nh`), rtnetlink/RCU rules, per-netns storage, and notifier consumers that react to `enum nexthop_event_type`.
- Integration role: this header bridges route lookup, route installation, FDB offload, and hardware-notification paths. The notifier structs provide a stable internal contract for drivers/switchdev-like listeners.
- Risks/study notes: many helpers require `rcu_read_lock()` or RTNL and assume correct `is_group` branching; group helpers may return `NULL` for invalid path indexes; flexible arrays use `__counted_by`; resilient groups add timer/work based rebalance state that is easy to misuse if lifetime rules are missed.

## `sources/bpf-next/include/net/nfc/digital.h`
- Purpose: public kernel interface for the NFC Digital protocol stack between the common digital stack and hardware drivers.
- Important symbols: `struct nfc_digital_ops` defines the driver contract for initiator/target mode configuration, async command exchange, listen modes, RF switching, and abort. `struct nfc_digital_dev` stores runtime state including poll sequencing, command work items, protocol state, payload sizing, CRC hooks, and driver-private data.
- Dependencies: built on top of generic NFC core types from `net/nfc/nfc.h` and `sk_buff`; uses workqueues, mutexes, delayed work, and driver-supplied callbacks.
- Integration role: drivers allocate/register an `nfc_digital_dev`, implement `nfc_digital_ops`, and let the common stack orchestrate polling, DEP exchanges, anti-collision, and target-mode behavior.
- Risks/study notes: async callbacks own/free returned `skb`s; timeouts are mandatory for forward progress; RF tech/framing enums are stack-driver ABI and must remain aligned across implementations.

## `sources/bpf-next/include/net/nfc/hci.h`
- Purpose: HCI-layer API for NFC controllers using the ETSI HCI model, including pipe/gate management and data exchange.
- Important symbols: `struct nfc_hci_ops` is the driver vtable; `struct nfc_hci_dev` carries transport queues, timers, LLC binding, gate/pipe maps, async callback state, firmware/version fields, and quirks. The header also defines HCI constants for gates, pipes, hosts, commands, and events.
- Dependencies: generic NFC core (`nfc.h`), LLC abstraction (`struct nfc_llc`), skbuff queues/work/timer infrastructure.
- Integration role: HCI drivers allocate/register an `nfc_hci_dev`, wire a lower-layer LLC/transport, then use helpers like `nfc_hci_send_cmd`, `nfc_hci_connect_gate`, and receive-path entrypoints such as `nfc_hci_recv_frame`.
- Risks/study notes: pipe IDs and gate arrays are fixed-size ABI-like protocol tables; `xmit` must transmit whole buffers synchronously; async callback bookkeeping in `nfc_hci_dev` implies strict serialization expectations.

## `sources/bpf-next/include/net/nfc/llc.h`
- Purpose: public interface for NFC LLC implementations that sit between HCI and a physical transport.
- Important symbols: `nfc_llc_allocate/free/start/stop`, `nfc_llc_rcv_from_drv`, `nfc_llc_xmit_from_hci`; callback typedefs `rcv_to_hci_t`, `xmit_to_drv_t`, `llc_failure_t`.
- Dependencies: depends directly on `nfc_hci_dev` and `sk_buff`.
- Integration role: abstracts transport-specific framing/flow control so HCI code can use named LLC implementations such as `LLC_NOP_NAME` or `LLC_SHDLC_NAME`.
- Risks/study notes: the header exposes only opaque `struct nfc_llc`; lifecycle ordering between HCI device and LLC instance matters, but implementation details are elsewhere.

## `sources/bpf-next/include/net/nfc/nci.h`
- Purpose: protocol definition header for NCI wire format, constants, command/response/notification opcodes, and packed packet layouts.
- Important symbols: protocol constants (`NCI_STATUS_*`, RF tech/protocol/interface enums, packet header macros like `nci_mt`, `nci_opcode_pack`), packed command/response structs (`nci_core_reset_cmd`, `nci_rf_disc_cmd`, `nci_rf_intf_activated_ntf`, etc.).
- Dependencies: generic NFC constants from `net/nfc/nfc.h`; heavy use of packed structs, flexible arrays, endianness-qualified types.
- Integration role: forms the binary contract between the host stack and NFCC firmware/transport layers; higher-level NCI core code builds/parses these structures directly.
- Risks/study notes: strongly ABI-sensitive; duplicated `NCI_OP_CORE_RESET_NTF` define appears twice; variable-length payload structs require exact length handling and version-specific parsing, especially for NCI 2.x.

## `sources/bpf-next/include/net/nfc/nci_core.h`
- Purpose: runtime/core API for NCI devices, tying transport drivers, the NFC core, HCI-over-NCI support, request/response handling, and SPI/UART transports together.
- Important symbols: `struct nci_ops` is the driver-facing vtable; `struct nci_dev` is the central runtime object with queues, workqueues, request completion state, targets, connection table, capabilities learned from reset/init, and stored activation data; `struct nci_conn_info`, `struct nci_hci_dev`, `struct nci_spi`, `struct nci_uart` cover subcomponents.
- Dependencies: built atop `nci.h`, `nfc.h`, kernel work/timer/completion infrastructure, `spi_device`, `tty_struct`.
- Integration role: transport drivers allocate/register an `nci_dev`, implement send/open/init/setup hooks, and then rely on common helpers for core commands, config, data exchange, NFCEE management, and HCI tunneling.
- Risks/study notes: lots of state machines (`enum nci_state`, flags, timers); config stubs differ by `CONFIG_*`; connection credit accounting and variable payload limits are central correctness points.

## `sources/bpf-next/include/net/nfc/nfc.h`
- Purpose: common NFC subsystem header defining device/target abstractions, generic driver ops, secure-element interfaces, and helper APIs.
- Important symbols: `struct nfc_ops`, `struct nfc_dev`, `struct nfc_target`, `struct nfc_se`, callback typedefs `data_exchange_cb_t` and `se_io_cb_t`. Helpers include device allocation/registration, general bytes helpers, target discovery/loss APIs, and vendor command reply builders.
- Dependencies: Linux NFC UAPI, device model, skbuff, rfkill, generic netlink info.
- Integration role: this is the base object model used by digital, HCI, and NCI stacks; lower-level stacks wrap an `nfc_dev` and expose standard operations upward to user space.
- Risks/study notes: vendor command reply helpers assume use inside a vendor `doit()` path; `nfc_dev` embeds many mutable runtime flags and active-target pointers, so driver callbacks must cooperate with core state transitions.

## `sources/bpf-next/include/net/nl802154.h`
- Purpose: public netlink ABI definition for 802.15.4 management commands, attributes, capabilities, scan metadata, and experimental security objects.
- Important symbols: `enum nl802154_commands`, `enum nl802154_attrs`, interface types, capability attrs, scan types/done reasons, CCA modes/options, peer/device/security-related enums under `CONFIG_IEEE802154_NL802154_EXPERIMENTAL`.
- Dependencies: only `linux/types.h`; this is largely a protocol/ABI header.
- Integration role: user space and kernel netlink handlers share these numeric IDs for PHY/interface setup, channel changes, scans, association, security tables, and capability reporting.
- Risks/study notes: multiple comments explicitly mark enum order as ABI-sensitive; experimental security attributes are config-gated, so consumers must account for build-time feature variance.

## `sources/bpf-next/include/net/nsh.h`
- Purpose: in-kernel definition of the Network Service Header format plus small helpers for parsing/building NSH in skbuffs.
- Important symbols: `struct nshhdr`, `struct nsh_md1_ctx`, `struct nsh_md2_tlv`, masks/shifts for version/flags/TTL/length/SPI/SI, `nsh_hdr()`, `nsh_hdr_len()`, getters/setters, and `nsh_push`/`nsh_pop`.
- Dependencies: `sk_buff` network header access, byte-order helpers implied by bit operations.
- Integration role: used by encapsulation/decapsulation paths implementing service function chaining.
- Risks/study notes: the header mixes RFC-like documentation with implementation constants; `NSH_M_EXP1/2` are declared as `0xFE/0xFF` even though `MD Type` field comments earlier discuss `0xF` for experimentation, so readers should distinguish MD Type vs next-protocol registries carefully.

## `sources/bpf-next/include/net/page_pool/helpers.h`
- Purpose: driver-facing inline convenience layer over page-pool allocation, fragmentation, DMA sync, and recycling.
- Important symbols: allocation wrappers (`page_pool_dev_alloc_pages`, `page_pool_dev_alloc_frag`, `page_pool_alloc_netmem`, `page_pool_dev_alloc_va`), ref/fragment helpers (`page_pool_fragment_page`, `page_pool_unref_page`, `page_pool_ref_page`), recycle/put helpers, DMA accessors, and unreadable-memory query.
- Dependencies: `page_pool/types.h`, `netmem`, DMA API, `CONFIG_PAGE_POOL_STATS`.
- Integration role: NIC/XDP drivers use this header on hot paths instead of touching `struct page_pool` internals directly.
- Risks/study notes: fragment accounting semantics are subtle; `dma_sync_size == -1` has special meaning; some helpers become no-ops or limited stubs depending on config; drivers using unreadable netmem must tolerate `netmem_address()==NULL`.

## `sources/bpf-next/include/net/page_pool/memory_provider.h`
- Purpose: extension API for plugging alternate memory providers into page pools and binding them to RX queues.
- Important symbols: `struct memory_provider_ops` with alloc/release/init/destroy/netlink fill/uninstall callbacks; `netif_mp_open_rxq`, `netif_mp_close_rxq`; helpers to annotate `net_iov` and to place accounted `netmem` into the pool allocation cache.
- Dependencies: `netmem`, `page_pool/types.h`, netdevice RX queue types, netlink extack, skbuff.
- Integration role: lets page_pool serve memory not backed by normal page allocator semantics, while still integrating with driver RX queues and page-pool cache accounting.
- Risks/study notes: `net_mp_netmem_place_in_cache()` is explicitly restricted to provider allocation paths and assumes caller already ensured cache capacity.

## `sources/bpf-next/include/net/page_pool/types.h`
- Purpose: core type definitions and configuration surface for page_pool, including parameters, stats, flags, alloc cache, provider hooks, and public function prototypes.
- Important symbols: pool flags (`PP_FLAG_DMA_MAP`, `PP_FLAG_DMA_SYNC_DEV`, `PP_FLAG_ALLOW_UNREADABLE_NETMEM`), `struct page_pool_params`, `struct page_pool`, `struct pp_alloc_cache`, provider params, stats structs, and creation/allocation/destruction prototypes.
- Dependencies: DMA direction types, ptr_ring, xarray, `netmem`, optional `CONFIG_PAGE_POOL_STATS` and `CONFIG_PAGE_POOL`.
- Integration role: central object model for high-performance RX memory recycling across networking drivers and XDP.
- Risks/study notes: `struct page_pool` layout is hot-path tuned with cacheline grouping; some APIs compile to stubs without `CONFIG_PAGE_POOL`; unreadable-netmem support requires driver opt-in and queue indexing.

## `sources/bpf-next/include/net/pfcp.h`
- Purpose: small protocol/header definition for PFCP tunneling/control support plus device-kind detection.
- Important symbols: `PFCP_PORT`, `struct pfcphdr`, node/session header variants, `struct pfcp_metadata`, headroom constants, helpers `pfcp_hdr*()`, and `netif_is_pfcp()`.
- Dependencies: UAPI Ethernet/IP/UDP/IPv6 headers, tunnel metadata, netdevice.
- Integration role: supports parsing PFCP packets on UDP/8805 and tagging metadata such as `seid` and node/session type.
- Risks/study notes: session header uses endian-dependent bitfields for message priority; `PFCP_VERSION_MASK` covers low 5 bits of `flags`, so users must know full flag layout externally.

## `sources/bpf-next/include/net/phonet/gprs.h`
- Purpose: minimal API for GPRS-over-Phonet pipe endpoint sockets.
- Important symbols: `pep_writeable`, `pep_write`, `pep_read`, `gprs_attach`, `gprs_detach`.
- Dependencies: only forward declarations for `sock` and `sk_buff`.
- Integration role: companion API for Phonet PEP sockets when used as GPRS transport endpoints.
- Risks/study notes: no type/context detail is exposed here; semantics depend entirely on out-of-header implementation.

## `sources/bpf-next/include/net/phonet/pep.h`
- Purpose: definitions for Phonet Pipe End Point sockets and in-band pipe protocol messages.
- Important symbols: `struct pep_sock` extends `pn_sock` with listener/connected state, credits, flow control, and pipe identifiers; `struct pnpipehdr` is the protocol header; enums define pipe messages, statuses, errors, states, sub-block types, and flow-control models.
- Dependencies: `sk_buff`, base Phonet definitions from `phonet.h`.
- Integration role: backs Phonet stream-style pipe endpoints, including control request queuing and credit-based flow control.
- Risks/study notes: `pep_sock` mixes listening and connected data in one struct; `PNPIPE_CTRLREQ_MAX` and credit counters suggest tight queueing semantics; wire message IDs are protocol-critical.

## `sources/bpf-next/include/net/phonet/phonet.h`
- Purpose: core in-kernel Phonet socket definitions, protocol registration hooks, sockaddr helpers, and send/bind/lookup APIs.
- Important symbols: `struct pn_sock` base embedding `struct sock`; helpers `pn_hdr`, `pn_msg`, sockaddr extraction functions, `phonet_protocol` registration structure, and protocol ops externs.
- Dependencies: Linux Phonet UAPI, skbuff, socket core.
- Integration role: shared foundation for Phonet datagram/PEP implementations and resource-based dispatch within the Phonet family.
- Risks/study notes: `pn_sock` must be first member of protocol-specific sockets; ioctl helper only handles resource add/delete and returns positive `1` for “not processed”, which callers must interpret correctly.

## `sources/bpf-next/include/net/phonet/pn_dev.h`
- Purpose: Phonet netdevice/address/route bookkeeping API.
- Important symbols: `struct phonet_device_list`, `struct phonet_device`, address add/del/get/lookup, route add/del/get/output, notifications, device init/exit, and proc sequence externs.
- Dependencies: list/spinlock, `net`, `net_device`, RCU.
- Integration role: manages per-net namespace Phonet-capable devices, address bitmaps, and simple routing/address-notify integration.
- Risks/study notes: address storage is a 64-bit bitmap, so valid address space here is compact and implementation-specific; route lookup has both RCU and non-RCU accessors.

## `sources/bpf-next/include/net/phy/realtek_phy.h`
- Purpose: tiny header exposing a Realtek PHY identifier constant.
- Important symbols: `PHY_ID_RTL_DUMMY_SFP`.
- Dependencies: none beyond include guards.
- Integration role: gives PHY drivers/common code a shared symbolic ID for a dummy SFP PHY case.
- Risks/study notes: essentially ABI-by-convention; no behavior is described here.

## `sources/bpf-next/include/net/pie.h`
- Purpose: definitions for the PIE AQM algorithm state, defaults, skb private metadata, and exported control functions.
- Important symbols: `struct pie_params`, `struct pie_vars`, `struct pie_stats`, `struct pie_skb_cb`; initializers `pie_params_init`, `pie_vars_init`; enqueue-time accessors; exported algorithm hooks `pie_drop_early`, `pie_process_dequeue`, `pie_calculate_probability`.
- Dependencies: qdisc timing/types via `pkt_sched.h`, ECN helpers, skbuff control buffer helpers.
- Integration role: used by the PIE qdisc implementation to maintain queue-delay-based probabilistic marking/dropping.
- Risks/study notes: skb CB use requires `qdisc_cb_private_validate`; defaults encode 15 ms target/update and 150 ms burst allowance; `avg_dq_rate` uses `WRITE_ONCE`, signaling concurrent readers.

## `sources/bpf-next/include/net/ping.h`
- Purpose: internal API for ICMP/ICMPv6 “ping sockets”.
- Important symbols: ping hash table sizing, `struct pingv6_ops` compatibility shim, `struct ping_iter_state`, `struct pingfakehdr`, and prototypes for bind/send/recv/error/procfs lifecycle.
- Dependencies: ICMP, per-net hash helpers, optional IPv6 module hooks, seq/procfs support.
- Integration role: supports kernel-managed datagram-style ping sockets while abstracting optional IPv6 support through function pointers.
- Risks/study notes: `pingv6_ops` is explicitly a compatibility indirection for modular IPv6; proc iteration state is separate from normal socket tables.

## `sources/bpf-next/include/net/pkt_cls.h`
- Purpose: major classifier/action frontend header for traffic control filters, ematches, qevents, and hardware offload control structures.
- Important symbols: `struct tcf_walker`, `struct tcf_block_ext_info`, `struct tcf_qevent`, `struct tcf_exts`, ematch types (`tcf_ematch`, `tcf_ematch_ops`, `tcf_ematch_tree`), many offload structs (`tc_cls_u32_offload`, `tc_cls_matchall_offload`, `tc_cls_bpf_offload`, qdisc offload option structs), and a large set of inline helpers for binding, executing actions, validating flags, and matching input devices.
- Dependencies: qdisc core, action API, net namespace, optional `CONFIG_NET_CLS`, `CONFIG_NET_CLS_ACT`, `CONFIG_NET_EMATCH`, `CONFIG_NET_TC_SKB_EXT`.
- Integration role: this is the shared control plane between classifiers, actions, qdiscs, and device offload drivers.
- Risks/study notes: behavior changes sharply across configs due to stubbed helpers; block sharing and chain semantics matter for class binding; many offload structs are de facto driver ABI and must track UAPI semantics precisely.

## `sources/bpf-next/include/net/pkt_sched.h`
- Purpose: common qdisc scheduler definitions, psched time model, watchdog API, qdisc registration, lookup, and offload-option structures for many schedulers.
- Important symbols: `psched_time_t`, `PSCHED_*` macros, `struct qdisc_watchdog`, `qdisc_run`, registration helpers, `psched_mtu`, and offload structs for CBS/ETF/MQPRIO/TAPRIO/TBF/FIFO/ETS/RED/GRED/PRIO/root.
- Dependencies: jiffies, ktime, netdevice, qdisc core, net namespace, UAPI `pkt_sched.h`.
- Integration role: foundational helper/API layer for qdisc implementations and netdevice driver qdisc offload hooks.
- Risks/study notes: psched is a tick-shifted nanosecond model, not raw ns; some offload helpers are only meaningful if corresponding configs are enabled; `qdisc_priv` uses `_Generic`, so compile-time type matters.

## `sources/bpf-next/include/net/pptp.h`
- Purpose: PPTP GRE framing definitions and a few helper constants/macros.
- Important symbols: PPP LCP echo constants, `WRAPPED` sequence helper macro, `struct pptp_gre_header`, `PPTP_HEADER_OVERHEAD`.
- Dependencies: GRE base header definitions and Linux integer types.
- Integration role: supports PPTP GRE encapsulation/decapsulation and sequence accounting.
- Risks/study notes: `WRAPPED` is a narrow heuristic for 24-bit window wrap detection; packed GRE header layout is wire-format sensitive.

## `sources/bpf-next/include/net/proto_memory.h`
- Purpose: helpers for per-protocol socket memory pressure detection and per-CPU memory-account batching.
- Important symbols: `SK_MEMORY_PCPU_RESERVE`, `sk_has_memory_pressure`, `proto_memory_pressure`, `sk_under_memory_pressure`, `proto_memory_allocated`, `proto_memory_pcpu_drain`, `sk_memory_allocated_add/sub`.
- Dependencies: socket core, memcg socket accounting, `net_hotdata`.
- Integration role: shared by transport protocols to maintain cheaper per-CPU socket memory accounting while still honoring global and memcg pressure.
- Risks/study notes: per-CPU counters flush only past configurable thresholds; `sk_bypass_prot_mem` bypasses protocol memory pressure but not memcg checks.

## `sources/bpf-next/include/net/protocol.h`
- Purpose: registration API and core type definitions for IP/IPv6 protocol dispatch and socket protocol switch tables.
- Important symbols: `struct net_protocol`, `struct inet6_protocol`, `struct net_offload`, `struct inet_protosw`, protocol arrays (`inet_protos`, `inet_offloads`, `inet6_protos`), and add/del/register APIs.
- Dependencies: IPv4/IPv6 headers, skbuff, netdevice; IPv6 pieces are config-gated.
- Integration role: used by L4/extension-header code to register packet handlers, error handlers, and socket type/protocol mappings with the networking core.
- Risks/study notes: `MAX_INET_PROTOS` is hard-fixed to 256; handler/error hooks are performance-critical and invoked from core receive paths; IPv6 offload flags reuse `net_offload.flags`.

## `sources/bpf-next/include/net/psample.h`
- Purpose: API for packet sampling groups and sample metadata delivery to psample consumers.
- Important symbols: `struct psample_group`, `struct psample_metadata`, group get/take/put, and `psample_sample_packet`.
- Dependencies: psample UAPI, list, net namespace, optional `CONFIG_PSAMPLE`.
- Integration role: lets switch/TC/driver code export sampled packets plus metadata such as truncation, ingress/egress ifindex, queue occupancy, latency, and user cookies.
- Risks/study notes: sampling call compiles to a no-op without `CONFIG_PSAMPLE`; metadata has validity bitfields, so producers must set the corresponding flags consistently.

## `sources/bpf-next/include/net/psnap.h`
- Purpose: registration API for SNAP protocol clients.
- Important symbols: `register_snap_client`, `unregister_snap_client`.
- Dependencies: forward declarations only.
- Integration role: lets protocol modules bind a receive callback for a specific SNAP descriptor on top of datalink framing.
- Risks/study notes: the header exposes no lifetime or locking rules; callback signature includes both current and original device, so clients likely see bridged/redirected traffic contexts.

## `sources/bpf-next/include/net/psp.h`
- Purpose: umbrella include for the PSP subsystem.
- Important symbols: only includes `uapi/linux/psp.h`, `net/psp/functions.h`, and `net/psp/types.h`.
- Dependencies: delegated to subheaders.
- Integration role: convenience top-level include for PSP consumers.
- Risks/study notes: explicit comment says no code should live here, so real semantics are entirely in the included headers.

## `sources/bpf-next/include/net/psp/functions.h`
- Purpose: driver-facing and kernel-facing helper API for PSP device management, encapsulation/receive, association lifetime, and socket/skbuff policy helpers.
- Important symbols: `psp_dev_create`, `psp_dev_unregister`, `psp_dev_encapsulate`, `psp_dev_rcv`, `psp_assoc_put`; under `CONFIG_INET_PSP`, helpers for per-socket association lookup, skb decrypted marking, skb coalescing compatibility, receive policy enforcement, and overhead computation.
- Dependencies: skbuff, RCU, UDP/TCP headers, socket core, PSP types.
- Integration role: glues PSP device drivers to normal socket/TCP paths, especially around decrypted skb tracking and per-flow association policy.
- Risks/study notes: receive policy checks rely on skb extensions (`SKB_EXT_PSP`) and RCU-protected per-socket associations; many helpers collapse to empty stubs when PSP is disabled, so callers must not rely on side effects in all builds.

## `sources/bpf-next/include/net/psp/types.h`
- Purpose: PSP core type definitions for device config, device/association objects, wire header, skb extension metadata, parsed keys, stats, and driver ops.
- Important symbols: `struct psphdr`, SPI/version/flag macros, `struct psp_dev`, `struct psp_assoc`, `struct psp_skb_ext`, `struct psp_dev_ops`, `struct psp_dev_caps`, `struct psp_dev_stats`.
- Dependencies: mutex/refcount, netdevice, workqueues, netlink extack, `uapi/linux/psp.h`.
- Integration role: defines the kernel-side data model shared by the PSP core and device drivers, including key rotation and association installation/removal.
- Risks/study notes: `struct psphdr` uses optional virtual context words (`vc[]`) but `PSP_HDR_SIZE` hardcodes no optional fields today; generation/key-phase/driver-private-data lifetimes are central to correctness.

## `sources/bpf-next/include/net/raw.h`
- Purpose: internal support for IPv4 raw sockets: hash tables, lookup/match helpers, receive/error hooks, proc iteration, and raw-socket private state.
- Important symbols: `struct raw_hashinfo`, `raw_hashfunc`, `raw_hashinfo_init`, `raw_v4_match`, `raw_hash_sk`, `raw_unhash_sk`, `struct raw_sock`, `raw_sk_bound_dev_eq`.
- Dependencies: inet socket layer, protocol dispatch, netns hash mixing, ICMP, optional procfs.
- Integration role: used by raw IPv4 receive/demux paths and `/proc` introspection.
- Risks/study notes: hash table size is fixed at 256 buckets; `raw_sk_bound_dev_eq` behavior changes with `CONFIG_NET_L3_MASTER_DEV` and sysctl `raw_l3mdev_accept`.

## `sources/bpf-next/include/net/rawv6.h`
- Purpose: IPv6 counterpart helpers/prototypes for raw sockets.
- Important symbols: `raw_v6_hashinfo`, `raw_v6_match`, `raw6_icmp_error`, `raw6_local_deliver`, `rawv6_rcv`, optional Mobility Header filter registration.
- Dependencies: `protocol.h`, `raw.h`, IPv6/MIP6 config options.
- Integration role: supports IPv6 raw-socket demux and ICMPv6 error delivery while reusing the shared raw hash infrastructure.
- Risks/study notes: optional MIP6 filter hooks mean the raw receive path can be extended by a single registered filter pair; actual concurrency rules are not visible here.

## `sources/bpf-next/include/net/red.h`
- Purpose: inline-heavy implementation support for RED/A-RED queue management, including parameter/state structs and core calculations.
- Important symbols: `struct red_parms`, `struct red_vars`, `struct red_stats`; helpers for `red_set_parms`, `red_calc_qavg*`, `red_action`, `red_adaptative_algo`, and flag parsing/validation.
- Dependencies: qdisc timing/types, ECN, DS field helpers, reciprocal division, random numbers.
- Integration role: qdisc implementations use these helpers to compute average queue size, drop/mark probabilities, idle decay, and adaptive max-P tuning.
- Risks/study notes: arithmetic is fixed-point and parameter-sensitive; comments explicitly describe divisionless approximations; flag validation enforces `NODROP` only with ECN.

## `sources/bpf-next/include/net/regulatory.h`
- Purpose: cfg80211 regulatory-domain data structures, request tracking, device regulatory flags, and convenient rule-construction macros.
- Important symbols: `struct regulatory_request`, `enum ieee80211_regulatory_flags`, `struct ieee80211_reg_rule`, `struct ieee80211_regdomain`, `REG_RULE`/`REG_RULE_EXT`.
- Dependencies: 802.11/nl80211 types, RCU, list handling.
- Integration role: shared internal representation for regulatory requests from core/user/driver/country-IE sources and the resulting per-band/channel rules.
- Risks/study notes: flag interactions are strict, especially `REGULATORY_WIPHY_SELF_MANAGED`; alpha2 special codes (`00/99/98/97`) are semantic control values, not ordinary countries.

## `sources/bpf-next/include/net/request_sock.h`
- Purpose: generic request-socket infrastructure used by connection-oriented protocols during half-open/accept-queue phases.
- Important symbols: `struct request_sock_ops`, `struct request_sock`, `struct request_sock_queue`, `struct fastopen_queue`, helpers for queue add/remove/length, `skb_steal_sock`, and `tcp_synack_window`.
- Dependencies: slab, spinlock, refcounting, socket core, timers, reset reasons.
- Integration role: TCP and similar protocols use this mini-socket abstraction to represent pending connection requests, manage TFO state, and hand off to accept queues.
- Risks/study notes: `skb_steal_sock()` has special syncookie/TCP_NEW_SYN_RECV logic; queue accounting distinguishes “young” requests; TFO state lives alongside normal accept queue with extra lifetime complexity.

## `sources/bpf-next/include/net/rose.h`
- Purpose: minimal ROSE protocol constant definition.
- Important symbols: `ROSE_ADDR_LEN`.
- Dependencies: none.
- Integration role: shared constant for Amateur Radio ROSE addressing.
- Risks/study notes: no behavior or structs are defined here.

## `sources/bpf-next/include/net/route.h`
- Purpose: core IPv4 routing interface, `rtable` definition, flow initialization helpers, route lookup APIs, PMTU/redirect helpers, and assorted inline utilities.
- Important symbols: `struct rtable`, `skb_rtable`, `rt_nexthop`, `inet_sk_init_flowi4`, `ip_route_output*`, `ip_route_input*`, `ip_route_connect`, `ip_route_newports`, `ip4_dst_hoplimit`, `ip_neigh_for_gw`, `ip_rt_put`.
- Dependencies: dst/flow/FIB/ARP/NDISC/inet socket/security/RCU infrastructure.
- Integration role: central header for IPv4 route resolution in output, input, multicast validation, PMTU, redirect, and neighbor resolution paths.
- Risks/study notes: many helpers assume correct skb dst or RCU context; `ip_route_connect` intentionally does a pre-port-allocation lookup then possibly a second lookup; `rtable` packs PMTU lock/value into bitfields.

## `sources/bpf-next/include/net/rpl.h`
- Purpose: small integration header for IPv6 RPL support.
- Important symbols: config-gated `rpl_init`/`rpl_exit` and SRH compress/decompress helpers `ipv6_rpl_srh_decompress/compress`.
- Dependencies: `linux/rpl.h`, optional `CONFIG_IPV6_RPL_LWTUNNEL`.
- Integration role: allows the IPv6 stack or lwtunnel code to hook in RPL initialization and source-routing-header compression logic.
- Risks/study notes: init/exit are silent stubs when the feature is disabled, so callers must tolerate “compiled out” behavior.

## `sources/bpf-next/include/net/rps-types.h`
- Purpose: tagged-pointer helpers for RPS table storage.
- Important symbols: `typedef unsigned long rps_tag_ptr`, `rps_tag_to_log`, `rps_tag_to_mask`, `rps_tag_to_table`.
- Dependencies: none besides integer types.
- Integration role: encodes table pointer plus low-bit metadata (`ilog2(size)`) in a single word for fast RPS lookups.
- Risks/study notes: assumes at least 5 low pointer bits are available/aligned; this is a low-level representation contract used by `rps.h`.

## `sources/bpf-next/include/net/rps.h`
- Purpose: Runtime Packet Steering / Receive Flow Steering definitions and inline helpers.
- Important symbols: `struct rps_map`, `struct rps_dev_flow`, `struct rps_sock_flow_table`, `rps_record_sock_flow`, `sock_rps_record_flow[_hash]`, `sock_rps_delete_flow`, queue tail/head helpers, and static keys `rps_needed`/`rfs_needed`.
- Dependencies: socket core, `net_hotdata`, static keys, `rps-types.h`, optional `CONFIG_RPS` / `CONFIG_RFS_ACCEL`.
- Integration role: records application CPU affinity for flows and supports steering RX processing or hardware flow filters accordingly.
- Risks/study notes: helpers rely on relaxed hints rather than strict CPU pinning; many operations use `READ_ONCE/WRITE_ONCE` with RCU; without `CONFIG_RPS` most helpers reduce to trivial stubs.

## `sources/bpf-next/include/net/rsi_91x.h`
- Purpose: interface header for Redpine/RSI 91x coexistence/module interaction.
- Important symbols: HAL queue IDs, `enum rsi_coex_queues`, `enum rsi_host_intf`, `struct rsi_proto_ops`, `struct rsi_mod_ops`, and extern `rsi_bt_ops`.
- Dependencies: skbuff.
- Integration role: defines the callback contract between a transport/protocol layer and pluggable modules such as Bluetooth coexistence support.
- Risks/study notes: queue numbers are hard-coded and likely firmware/transport ABI; `recv_pkt` consumes raw message bytes rather than skb, unlike send path.

## `sources/bpf-next/include/net/rstreason.h`
- Purpose: canonical enumeration of socket reset reasons plus mapping from skb drop reasons to reset reasons.
- Important symbols: `DEFINE_RST_REASON` macro list, `enum sk_rst_reason`, `sk_rst_convert_drop_reason`.
- Dependencies: drop-reason core and MPTCP UAPI.
- Integration role: provides a shared reason vocabulary for TCP/MPTCP reset generation, metrics, tracing, or diagnostics.
- Risks/study notes: enum ordering intentionally mirrors both skb drop reasons and fixed MPTCP RFC-defined reset codes; conversion helper only maps a subset of drop reasons and falls back to `NOT_SPECIFIED` otherwise.
