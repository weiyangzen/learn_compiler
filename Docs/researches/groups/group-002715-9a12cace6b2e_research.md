## `sources/bpf-next/drivers/net/vmxnet3/vmxnet3_drv.c`
- Purpose: main vmxnet3 PCI/netdev driver implementation. It owns device discovery, queue/ring allocation, BAR register programming, interrupt/NAPI wiring, TX/RX datapaths, reset flows, suspend/resume, VLAN/multicast programming, and shared-memory ABI setup for the VMware hypervisor.
- Important symbols/config: `vmxnet3_adapter`, `vmxnet3_tx_queue`, `vmxnet3_rx_queue`, `vmxnet3_activate_dev`, `vmxnet3_quiesce_dev`, `vmxnet3_tq_xmit`, `vmxnet3_rq_rx_complete`, `vmxnet3_setup_driver_shared`, `vmxnet3_probe_device`, `vmxnet3_open`/`vmxnet3_close`. Behavior is heavily gated by `VMXNET3_VERSION_GE_*`, interrupt mode (`MSI-X`/`MSI`/`INTx`), queue sharing mode, XDP enablement, and capability registers like `DCR`/`PTCR`.
- Dependencies/integration: uses Linux PCI, DMA, netdev, NAPI, page-pool, XDP, ethtool glue, and power-management APIs. Integrates with ABI structs and register macros from `vmxnet3_int.h`/`vmxnet3_defs.h`, and delegates XDP paths to `vmxnet3_xdp.c`.
- Risks: many state transitions depend on `VMXNET3_STATE_BIT_RESETTING` and `VMXNET3_STATE_BIT_QUIESCED`; ring bookkeeping must preserve DMA map/unmap symmetry; RX refill/out-of-order completion logic is subtle; multiple version-specific feature branches change descriptor layouts and queue config; LRO/XDP/tunnel offload interactions are easy regression points; several `BUG_ON`/`WARN_ON_ONCE` sites turn bad assumptions into hard failures.
- Study notes: read in lifecycle order: `probe` -> `create_queues` -> `activate_dev` -> `*_xmit`/`*_rx_complete` -> `quiesce/reset/remove`. The BAR0 producer updates and BAR1 command channel are the main device control surfaces.

## `sources/bpf-next/drivers/net/vmxnet3/vmxnet3_ethtool.c`
- Purpose: ethtool-facing control and observability layer for vmxnet3. It exposes stats, register dumps, WOL, link settings, ring sizing, RSS controls, interrupt coalescing, channels, and feature toggles.
- Important symbols/config: stat descriptor tables (`vmxnet3_tq_dev_stats`, `vmxnet3_rq_driver_stats`, etc.), `vmxnet3_get_stats64`, `vmxnet3_fix_features`, `vmxnet3_features_check`, `vmxnet3_set_features`, `vmxnet3_set_ringparam`, `vmxnet3_set_rss_hash_opt`, `vmxnet3_set_coalesce`, and `vmxnet3_ethtool_ops`.
- Dependencies/integration: updates the same shared driver area programmed by `vmxnet3_drv.c`, sends device commands via `VMXNET3_REG_CMD`, and uses capability helpers like `vmxnet3_check_ptcapability`. Tunnel filtering depends on `vxlan.h`/`geneve.h` port constants and XDP status via `vmxnet3_xdp_enabled`.
- Risks: feature toggles are not just software flags; they mutate device capability registers and shared ABI fields. Ring changes and some RSS/coalesce operations force full quiesce/reset/recreate cycles, so failure handling must leave the device consistent. Register-dump layout is versioned and explicitly coupled to userspace expectations.
- Study notes: this file is the policy/control companion to the fast path. Compare `vmxnet3_declare_features` in `vmxnet3_drv.c` with `vmxnet3_set_features` here to see default-vs-runtime feature negotiation.

## `sources/bpf-next/drivers/net/vmxnet3/vmxnet3_int.h`
- Purpose: internal contract header for the vmxnet3 driver. It defines queue/ring/container structs, stats structs, feature/version macros, capability constants, register access helpers, and cross-file function declarations.
- Important symbols/config: `vmxnet3_cmd_ring`, `vmxnet3_comp_ring`, `vmxnet3_tx_buf_info`, `vmxnet3_tx_queue`, `vmxnet3_rx_buf_info`, `vmxnet3_rx_queue`, `vmxnet3_adapter`, `VMXNET3_VERSION_GE_*`, `VMXNET3_MAP_*`, default/max ring sizes, XDP-related members (`page_pool`, `xdp_rxq`, `xdp_bpf_prog`), and BAR read/write macros.
- Dependencies/integration: pulls in Linux networking, PCI, DMA, page-pool, and BPF/XDP headers plus `vmxnet3_defs.h`. All `.c` files in this subset depend on its struct layout and inline helpers.
- Risks: this header effectively defines in-driver ABI between compilation units. Changes to fields like queue alignment, ring sizing, or `vmxnet3_adapter` state bits ripple widely. The version and capability macros are central to avoiding incompatible register/descriptor usage.
- Study notes: treat this as the map for the rest of the driver. The queue structs make the ownership split clear: command rings feed hardware, completion rings consume hardware state, and `buf_info` arrays close the DMA lifetime loop.

## `sources/bpf-next/drivers/net/vmxnet3/vmxnet3_xdp.c`
- Purpose: vmxnet3 XDP support, including program attach/detach, XDP_TX/REDIRECT/PASS processing, page-pool-backed RX handling, and ndo-based XDP transmit.
- Important symbols/config: `vmxnet3_xdp_set`, `vmxnet3_xdp`, `vmxnet3_xdp_xmit`, `vmxnet3_xdp_xmit_frame`, `vmxnet3_run_xdp`, `vmxnet3_process_xdp`, `vmxnet3_process_xdp_small`, `vmxnet3_build_skb`, and `vmxnet3_xdp_get_tq`.
- Dependencies/integration: relies on queue/ring internals from `vmxnet3_int.h`, page-pool DMA ownership, and driver reset/recreate helpers from `vmxnet3_drv.c`. RX completion in the main driver dispatches into this file when SOP/EOP and XDP conditions match.
- Risks: toggling XDP can force device quiesce, RX queue destruction, and recreation; error paths must not leak pages or leave state bits stale. `XDP_PASS` must rebuild SKBs correctly after BPF-adjusted offsets/lengths. TX uses both mapped userspace-style XDP frames and page-pool-backed frames, so DMA handling differs by path.
- Study notes: the most useful mental split is control plane (`vmxnet3_xdp_set`) versus dataplane (`vmxnet3_run_xdp` and the two `process_xdp*` helpers). Note the explicit LRO incompatibility and MTU cap enforcement.

## `sources/bpf-next/drivers/net/vmxnet3/vmxnet3_xdp.h`
- Purpose: small XDP-facing header for vmxnet3. It publishes XDP entry points and frame geometry constants used by the RX/page-pool path.
- Important symbols/config: `VMXNET3_XDP_HEADROOM`, `VMXNET3_XDP_RX_TAILROOM`, `VMXNET3_XDP_RX_OFFSET`, `VMXNET3_XDP_MAX_FRSIZE`, `VMXNET3_XDP_MAX_MTU`, plus prototypes for `vmxnet3_xdp`, `vmxnet3_xdp_xmit`, `vmxnet3_process_xdp*`, `vmxnet3_pp_get_buff`, and inline `vmxnet3_xdp_enabled`.
- Dependencies/integration: depends on kernel BPF/XDP headers and `vmxnet3_int.h`. These constants shape the page-pool buffer layout used by both the main RX path and XDP conversion logic.
- Risks: the MTU/frame-size formulas are correctness-critical; changing them affects attach-time validation and whether a page can hold packet data plus metadata. `vmxnet3_xdp_enabled` uses RCU access, so callers assume standard RCU lifetime rules.
- Study notes: this file is mostly policy constants. The derived `VMXNET3_XDP_MAX_MTU` explains why XDP attach rejects oversized MTUs in `vmxnet3_xdp.c`.

## `sources/bpf-next/drivers/net/vrf.c`
- Purpose: Linux VRF virtual netdevice implementation. It creates an L3 master device that steers ingress/egress traffic into a VRF-specific routing table and manages enslaved interfaces, FIB rules, and per-netns VRF policy.
- Important symbols/config: `struct net_vrf`, `struct vrf_map`, `vrf_xmit`, `vrf_l3_rcv`, `vrf_l3_out`, `vrf_rtable_create`, `vrf_rt6_create`, `vrf_newlink`, `vrf_add_slave`/`vrf_del_slave`, `vrf_map_register_dev`, `vrf_fib_rule`, and the `strict_mode` sysctl. `FIB_RULE_PREF`, `HT_MAP_BITS`, and the per-netns `vrf_net_id` anchor policy/state.
- Dependencies/integration: tightly integrated with rtnetlink, l3mdev hooks, IPv4/IPv6 routing, netfilter hooks, neighbor output, sysctl, and per-net namespaces. It registers an RTNL link type (`"vrf"`) and a table-lookup callback for l3mdev.
- Risks: packet handling rewrites `skb->dev`, `skb_iif`, `dst`, and conntrack state across netfilter/routing transitions; mistakes here can cause loops, wrong table lookups, or duplicated packet taps. Strict-mode enforcement depends on the `vrf_map` bookkeeping staying exact under add/remove races. IPv6 has separate link-scope/NDISC exceptions that are easy to overlook.
- Study notes: there are two major concerns interleaved here: control plane (`newlink`, slave management, FIB rules, sysctl strict mode) and data plane (`vrf_ip*_out`, `vrf_ip*_rcv`, `vrf_finish_output*`). Follow them separately.

## `sources/bpf-next/drivers/net/vsockmon.c`
- Purpose: minimal monitoring netdevice for AF_VSOCK traffic, analogous to `nlmon` for netlink. It exposes vsock packets via a synthetic link type.
- Important symbols/config: `struct vsockmon`, `vsockmon_open`, `vsockmon_close`, `vsockmon_xmit`, `vsockmon_get_stats64`, `vsockmon_change_mtu`, `vsockmon_setup`, and `vsockmon_link_ops`. `DEFAULT_MTU` is derived from virtio-vsock max payload plus monitor header size.
- Dependencies/integration: depends on `vsock_tap` registration APIs, rtnl link registration, AF_VSOCK UAPI header format, and per-cpu lightweight stats helpers.
- Risks: functionality is intentionally small, so correctness hinges on lifecycle pairing of `vsock_add_tap`/`vsock_remove_tap` and MTU validation against `struct af_vsockmon_hdr`. The transmit path drops all outgoing SKBs after counting them, which is expected for a monitor device but easy to misread.
- Study notes: this file is a good example of a pure observation device: open/close wires a tap, tx is a sink, and stats are receive-side mirror counts.

## `sources/bpf-next/drivers/net/vxlan/Makefile`
- Purpose: Kbuild manifest for the VXLAN driver subtree.
- Important symbols/config: `obj-$(CONFIG_VXLAN) += vxlan.o` and `vxlan-objs := vxlan_core.o vxlan_multicast.o vxlan_vnifilter.o vxlan_mdb.o`.
- Dependencies/integration: when `CONFIG_VXLAN` is enabled, Kbuild links a composite `vxlan.o` from four implementation objects, separating core dataplane, multicast support, VNI filtering, and MDB handling.
- Risks: build composition only; changes here alter object inclusion and link order. Any new source file for VXLAN features must be added here or it will not be built into the module/object.
- Study notes: this is the only visible build metadata for VXLAN in the prompt, so it is the authoritative view of that submodule split within this subset.
