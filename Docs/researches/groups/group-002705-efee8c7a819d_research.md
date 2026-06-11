## `sources/bpf-next/drivers/net/slip/slip.c`
Purpose: Linux SLIP line discipline and netdevice implementation bridging a TTY line to IPv4 packets, with optional CSLIP compression, SLIP6 printable encoding, and “smart” keepalive/outfill behavior.

- Important symbols: `struct net_device **slip_devs`, module param `slip_maxdev`, buffer lifecycle helpers (`sl_alloc_bufs`, `sl_realloc_bufs`, `sl_free_bufs`), TX/RX paths (`sl_xmit`, `sl_encaps`, `slip_transmit`, `slip_receive_buf`, `sl_bump`), line discipline ops `sl_ldisc`, netdev ops `sl_netdev_ops`.
- Configuration gates: `SL_INCLUDE_CSLIP` enables Van Jacobson header compression via `slhc_*`; `CONFIG_SLIP_MODE_SLIP6` swaps escaping to 6-bit printable transport; `CONFIG_SLIP_SMART` adds timers/ioctls for `keepalive`, `outfill`, and lease handling.
- Dependencies: TTY line discipline APIs, netdevice registration/lifecycle, skbuff allocation/injection (`netif_rx`), rtnl serialization, workqueue/timer APIs, and optionally `net/slhc_vj.h`.
- Integration role: creates dynamic `slN` devices on `slip_open()`, binds them to `tty->disc_data`, registers/unregisters a netdevice per active channel, and maps SLIP-encoded frames to `ETH_P_IP` skbs.
- Risks: heavy shared-state concurrency across TTY callbacks, workqueue, timers, and netdevice ops; buffer reallocation while active relies on careful lock/`xchg()` ordering; `slip_exit()` comments acknowledge async hangup teardown is imperfect; driver is IPv4-centric in visible code (`skb->protocol = ETH_P_IP`).
- Study notes: follow state transitions around `slip_open`/`slip_close`/`slip_exit`; inspect how `SLF_*` bits gate parser state and smart timers; note that MTU changes mutate both internal buffer sizing and `dev->mtu`.

## `sources/bpf-next/drivers/net/slip/slip.h`
Purpose: private SLIP driver definitions shared by `slip.c`, including protocol constants, build-time mode selection, and the per-channel `struct slip`.

- Important symbols: `SL_INCLUDE_CSLIP`, `SL_MODE_DEFAULT`, `SL_NRUNIT`, `SL_MTU`, byte-stuffing constants `END/ESC/ESC_END/ESC_ESC`, and `struct slip` fields for TTY/netdev linkage, TX/RX buffers, mode flags, optional timers, and optional CSLIP state.
- Configuration: `CONFIG_INET && CONFIG_SLIP_COMPRESSED` defines `SL_INCLUDE_CSLIP`; `CONFIG_SLIP_MODE_SLIP6` and `CONFIG_SLIP_SMART` enlarge `struct slip`.
- Dependencies: kernel TTY, netdevice, timer, and optional CSLIP definitions from included headers upstream of this file.
- Integration role: this is the ABI between the implementation file and the rest of the SLIP driver internals; mode bits directly drive device type and parser/encoder behavior.
- Risks: structure layout is highly config-sensitive; comments show legacy evolution and some semantics are implicit, e.g. `flags` mixes parser state and operational state.
- Study notes: `mode` values are additive bitfields, not an enum-only choice; `SL_MODE_DEFAULT` changes depending on compression support.

## `sources/bpf-next/drivers/net/sungem_phy.c`
Purpose: PHY support library for sungem MAC drivers, handling PHY identification, init/suspend sequences, autonegotiation setup, forced link modes, and link status decoding for multiple Broadcom and Marvell chips.

- Important symbols: MDIO helpers (`sungem_phy_read/write`), `reset_one_mii_phy()`, vendor-specific init/suspend/read functions, `struct mii_phy_ops` / `struct mii_phy_def` tables, and exported `sungem_phy_probe()`.
- Dependencies: generic MII register definitions, `linux/sungem_phy.h` for chip-specific register macros and `struct mii_phy`, OF access under `CONFIG_PPC_PMAC`, and MDIO callbacks supplied by the MAC driver.
- Integration role: `sungem_phy_probe()` resets a PHY, reads `MII_PHYSID*`, selects a definition from `mii_phy_table`, and leaves later control to the matched ops table.
- Risks: many init sequences are opaque “magic” register writes copied from firmware/Darwin comments; several comments explicitly note missing specs and uncertain behavior; link interpretation differs across copper/fiber-capable PHYs and depends on nonstandard registers.
- Study notes: distinguish three layers: generic MII helpers, vendor families (`genmii`, `bcm54xx`, `marvell`), and per-chip `mii_phy_def` registrations; `magic_aneg` hints that some PHYs need vendor-specific link interpretation beyond plain BMCR/BMSR.

## `sources/bpf-next/drivers/net/tap.c`
Purpose: common TAP backend library that exposes character devices/files representing per-queue packet endpoints and connects them to a `tap_dev` owned by another netdevice-style driver.

- Important symbols: queue lifecycle (`tap_set_queue`, `tap_enable_queue`, `tap_disable_queue`, `tap_put_queue`), ingress bridge `tap_handle_frame()`, userspace I/O paths (`tap_get_user`, `tap_put_user`, `tap_do_read`, `tap_sendmsg`, `tap_recvmsg`), cdev management (`tap_create_cdev`, `tap_destroy_cdev`), and minor allocation via `major_info`/`idr`.
- Dependencies: skbuff/ptr_ring/socket core, rtnl+RCU synchronization, virtio net header helpers from `tun_vnet.h`, zerocopy and XDP buffer support, and embedding driver callbacks stored in `struct tap_dev`.
- Integration role: outbound packets from a lower device are intercepted by `tap_handle_frame()` and queued to a selected `tap_queue`; inbound userspace writes are converted into skbs and transmitted through `dev_queue_xmit()`.
- Configuration/behavior: supports `IFF_VNET_HDR`, multiqueue, tun/tap-compatible ioctls, optional zerocopy when lower device features permit, and receive-side segmentation/GSO mediation.
- Risks: subtle RCU/reference counting between `tap_dev`, `tap_queue`, file lifetime, and pending skb ownership; queue index reshuffling in `tap_disable_queue()` must stay consistent under concurrent readers; ioctl offload logic inverts some tun/tap expectations for RX offloads.
- Study notes: read the top RCU comment carefully; the code is a library, not a standalone device driver, so `tap_dev` methods like `count_rx_dropped`/`update_features` are supplied elsewhere.

## `sources/bpf-next/drivers/net/team/Kconfig`
Purpose: Kconfig entrypoints for the network team driver and its pluggable transmit modes.

- Important symbols/config: `NET_TEAM` root tristate plus mode tristates `NET_TEAM_MODE_BROADCAST`, `..._ROUNDROBIN`, `..._RANDOM`, `..._ACTIVEBACKUP`, `..._LOADBALANCE`.
- Integration role: controls which mode modules are built and available for runtime `request_module("team-mode-%s")` loading from core code.
- Dependencies: all mode entries depend on `NET_TEAM`.
- Risks: help text is the only visible place explaining some mode semantics, especially load-balance’s dependence on a userspace-supplied BPF hash function.
- Study notes: the module names in help text match aliases expected by core mode loading.

## `sources/bpf-next/drivers/net/team/Makefile`
Purpose: build wiring for the team subsystem.

- Important symbols/config: `team-y := team_core.o team_nl.o`; optional mode objects keyed by corresponding `CONFIG_NET_TEAM_MODE_*`.
- Integration role: core driver always bundles generic-netlink support when `CONFIG_NET_TEAM` is enabled; each mode is a separate module/object.
- Risks: none in logic, but it confirms `team_nl.c` is not optional once team core is built.
- Study notes: module split mirrors runtime mode registration in the source.

## `sources/bpf-next/drivers/net/team/team_core.c`
Purpose: main Ethernet team virtual netdevice implementation, covering mode registration/switching, port enslaving, RX/TX data paths, options, stats, generic netlink control plane, and notifier integration.

- Important symbols: option framework (`team_option`, `team_option_inst`, `team_options_register/unregister`, `team_option_set/get`), mode framework (`team_mode_register`, `team_change_mode`), port control (`team_port_add/del`, RX/TX enable paths), queue override machinery, netdev ops `team_netdev_ops`, rtnl link ops `team_link_ops`, and generic-netlink family `team_nl_family`.
- Dependencies: `linux/if_team.h` for core structs and mode API, generic netlink, rtnetlink, notifier chain, VLAN syncing, netpoll, ethtool, and generated `team_nl.h` policy/ops tables.
- Integration role: registers link kind `"team"`, exposes mode-independent options like `mode`, `notify_peers_*`, `mcast_rejoin_*`, and per-port controls, then delegates data-plane behavior to currently selected `team_mode`.
- Concurrency model: RTNL guards most structural mutations; RX/TX fast paths use RCU and per-CPU stats; delayed works emit peer notifications and multicast rejoins outside direct control-plane calls.
- Risks: this file mixes many concerns and lifetimes; mode changes require no ports present; port addition/removal unwinds many stacked side effects; option/event broadcasting toggles `changed/removed` bits in-place, so ordering matters; notifier recursion is explicitly guarded via `team->notifier_ctx`.
- Study notes: the file is easiest to read in layers: option system, mode system, port lifecycle, netdev ops, netlink/event emission, notifier handling. Queue override (`queue_id`/`priority`) is a secondary TX selection path independent of mode logic.

## `sources/bpf-next/drivers/net/team/team_mode_activebackup.c`
Purpose: active-backup team mode selecting exactly one active egress/ingress port at a time.

- Important symbols: `struct ab_priv { active_port, ap_opt_inst_info }`, RX filter `ab_receive()`, TX path `ab_transmit()`, option `activeport`.
- Dependencies: team core’s mode API, RCU for active port pointer, option change notifications through `team_option_inst_set_change()`.
- Integration role: registers mode kind `"activebackup"` and exposes one mode-specific option allowing userspace to set the active port by ifindex.
- Risks: `ab_active_port_set()` does not itself mark the option changed; state-change notification relies on core option-setting/event paths and `ab_port_leave()` only clears on port removal. RX exact-delivery semantics mean inactive-port traffic is left for exact-match handling rather than consumed.
- Study notes: there is no automatic active-port election in visible code; selection appears userspace-driven.

## `sources/bpf-next/drivers/net/team/team_mode_broadcast.c`
Purpose: broadcast team mode that transmits each skb on all tx-able ports.

- Important symbols: `bc_transmit()` clones the skb for every eligible port except the last, then sends the original on the last port.
- Dependencies: team mode API and `team_dev_queue_xmit()`.
- Integration role: registers mode kind `"broadcast"`; also reuses core helpers to force port MAC address to the team MAC on port enter/address changes.
- Risks: cloning failures silently reduce fanout; return value reflects whether any transmit succeeded, not whether all did.
- Study notes: no custom receive logic; RX falls back to team core defaults.

## `sources/bpf-next/drivers/net/team/team_mode_loadbalance.c`
Purpose: load-balancing mode with programmable hash selection, optional hash-to-port mapping table, and per-hash/per-port TX byte statistics exposed as team options.

- Important symbols: `struct lb_priv`, `struct lb_priv_ex`, `struct lb_port_priv`, BPF program state `fp/orig_fprog`, selector functions (`lb_hash_select_tx_port`, `lb_htpm_select_tx_port`), mode options `bpf_hash_func`, `lb_tx_method`, `lb_tx_hash_to_port_mapping`, `lb_hash_stats`, `lb_port_stats`, `lb_stats_refresh_interval`.
- Dependencies: classic socket filter/BPF program creation (`bpf_prog_create`), per-CPU stats, delayed work for stats refresh, team option framework, and RCU for BPF/port mapping pointers.
- Integration role: registers mode kind `"loadbalance"` and extends core with programmable port selection plus monitoring surfaces userspace can poll via netlink.
- Risks: stats refresh walks all CPUs and all 256 hash buckets under RTNL-driven delayed work; BPF handling stores both compiled program and original filter blob and must synchronize destruction; mapping setters only accept currently TX-enabled ports, so topology changes can invalidate mappings.
- Study notes: the transmitted hash is only 8 bits, formed by XOR-folding the 32-bit BPF result; port removal calls `lb_tx_hash_to_port_mapping_null_port()` to clear stale mappings and trigger option-change events.

## `sources/bpf-next/drivers/net/team/team_mode_random.c`
Purpose: random team mode choosing a random tx-enabled port per skb.

- Important symbols: `rnd_transmit()` uses `get_random_u32_below(team->tx_en_port_count)` then `team_get_first_port_txable_rcu()`.
- Dependencies: team mode API and kernel random API.
- Integration role: registers mode kind `"random"`; uses core helpers to mirror team MAC onto ports.
- Risks: choice is over `tx_en_port_count`, then corrected by walking to the first txable port from that index; fairness depends on helper behavior not shown here.
- Study notes: no per-mode state or receive override.

## `sources/bpf-next/drivers/net/team/team_mode_roundrobin.c`
Purpose: round-robin team mode that cycles egress packets across tx-enabled ports.

- Important symbols: `struct rr_priv { sent_packets; }`, `rr_transmit()` uses `team_num_to_port_index(team, sent_packets++)`.
- Dependencies: team mode API.
- Integration role: registers mode kind `"roundrobin"`; like broadcast/random, it mirrors team MAC onto ports via shared core helpers.
- Risks: `sent_packets` increments without visible locking/atomicity, so exact fairness is approximate under concurrency.
- Study notes: very small mode; most semantics come from team core’s TX-enabled port indexing helpers.

## `sources/bpf-next/drivers/net/team/team_nl.c`
Purpose: auto-generated generic-netlink policy and op table for the team family, derived from `Documentation/netlink/specs/team.yaml`.

- Important symbols: `team_attr_option_nl_policy`, `team_item_option_nl_policy`, `team_nl_policy`, and `team_nl_ops`.
- Dependencies: generic netlink, netlink attribute policy macros, `uapi/linux/if_team.h`, and the handler functions implemented in `team_core.c`.
- Integration role: centralizes policy/dispatch metadata consumed by `team_core.c`’s `team_nl_family`.
- Risks: marked generated; manual edits would be overwritten. Validation is `GENL_DONT_VALIDATE_STRICT` for all ops, so semantic checks are deferred to core handler code.
- Study notes: this file defines only schema/dispatch tables, not business logic.

## `sources/bpf-next/drivers/net/team/team_nl.h`
Purpose: generated declarations for the team generic-netlink policy and handler entry points.

- Important symbols: extern declarations for the policy arrays and `team_nl_ops`, plus prototypes for `team_nl_*_doit`.
- Dependencies: same generated schema lineage as `team_nl.c`, plus `uapi/linux/if_team.h`.
- Integration role: lets `team_core.c` include generated netlink metadata without duplicating declarations.
- Risks: generated header must stay in sync with generated C and UAPI enum space.
- Study notes: nothing mode-specific lives here.

## `sources/bpf-next/drivers/net/thunderbolt/Kconfig`
Purpose: Kconfig entry for Thunderbolt/USB4 networking.

- Important symbols/config: `USB4_NET` tristate, depends on `USB4 && INET`.
- Integration role: enables module `thunderbolt_net` implementing Apple ThunderboltIP/USB4NET interoperability.
- Risks: dependency on `INET` indicates visible implementation targets standard IP networking only.
- Study notes: help text explicitly claims interoperability with Windows/macOS implementations of the same protocol.

## `sources/bpf-next/drivers/net/thunderbolt/Makefile`
Purpose: build rules for the Thunderbolt/USB4 networking driver.

- Important symbols/config: `thunderbolt_net-objs := main.o trace.o`; `CFLAGS_trace.o := -I$(src)` for tracepoint include path resolution.
- Integration role: packages runtime logic and tracepoint instantiation into a single module.
- Risks: tracepoint generation depends on include-path setup; that explains the special CFLAGS.
- Study notes: small but confirms `trace.c` exists solely to materialize tracepoints.

## `sources/bpf-next/drivers/net/thunderbolt/main.c`
Purpose: Thunderbolt/USB4 network driver implementing the USB4NET/ThunderboltIP control protocol and high-speed DMA data path over Thunderbolt XDomains.

- Important symbols: wire structs (`thunderbolt_ip_*` headers/messages), driver state `struct tbnet`, login/logout request-response helpers, DMA ring management (`tbnet_alloc_rx_buffers`, `tbnet_alloc_tx_buffers`, `tbnet_free_buffers`), NAPI poller `tbnet_poll`, TX path `tbnet_start_xmit`, lifecycle hooks (`tbnet_open/stop/probe/remove/suspend/resume`).
- Dependencies: Thunderbolt/XDomain service APIs, DMA-mapped `tb_ring` rings, NAPI/netdevice APIs, checksum helpers for IPv4/IPv6, tracepoints from `trace.h`, and property directory registration for service discovery.
- Configuration/protocol: module param `e2e` controls advertising/use of end-to-end flow control; property directory exposes `prtcstns` flags like `TBNET_E2E`, `TBNET_MATCH_FRAGS_ID`, `TBNET_64K_FRAMES`; MTU supports up to ~64 KiB minus Ethernet header.
- Integration role: on open, allocates Tx/Rx rings and hop IDs, negotiates with peer via config packets, enables DMA paths after mutual login, fragments large packets into fixed-size Thunderbolt frames, and reassembles them on Rx into GRO-fed skbs.
- Risks: connection state spans delayed work, workqueues, NAPI, DMA rings, and suspend/resume; TX error unwind decrements `tx_ring.cons` by `frame_index`, which is subtle; visible stats are plain fields, not per-CPU/atomic; checksum fixup path handles several protocol cases manually and returns failure on unsupported layouts.
- Study notes: read control plane (`tbnet_login_*`, `tbnet_connected_work`, `tbnet_tear_down`) separately from data plane (`tbnet_poll`, `tbnet_start_xmit`); frame reassembly validation in `tbnet_check_frame()` is key for correctness and error accounting.

## `sources/bpf-next/drivers/net/thunderbolt/trace.c`
Purpose: tracepoint instantiation unit for the Thunderbolt network driver.

- Important symbols: `#define CREATE_TRACE_POINTS` then include of `trace.h`.
- Dependencies: generated tracepoint definitions in local `trace.h`.
- Integration role: produces the actual tracepoint objects used by the main driver.
- Risks: none beyond standard tracepoint one-definition requirements.
- Study notes: implementation is intentionally minimal.

## `sources/bpf-next/drivers/net/thunderbolt/trace.h`
Purpose: tracepoint definitions for frame allocation/free, frame-level RX/TX events, and skb lifecycle events in the Thunderbolt networking driver.

- Important symbols: event classes `tbnet_frame`, `tbnet_ip_frame`, `tbnet_skb`; concrete events like `tbnet_alloc_rx_frame`, `tbnet_invalid_rx_ip_frame`, `tbnet_tx_skb`, `tbnet_consume_skb`.
- Dependencies: tracepoint infrastructure, DMA direction enums, `struct sk_buff`.
- Integration role: instrumentation hooks used throughout `main.c` to observe DMA buffer lifecycle and protocol framing behavior.
- Risks: tracepoints expose pointer values and physical DMA addresses to tracing consumers, which is typical kernel tracing behavior but sensitive in some environments.
- Study notes: `TRACE_INCLUDE_PATH`/`TRACE_INCLUDE_FILE` explain the Makefile include-path tweak; the event payloads are compact and map closely to critical driver state transitions.
