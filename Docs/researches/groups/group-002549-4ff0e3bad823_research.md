## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/en_ethtool.c`
Purpose: implements the driver’s `ethtool_ops` surface for mlx4 Ethernet ports: identification, link settings, stats, RSS, flow steering, coalescing, channels, module EEPROM, WoL, and private flags.

Important symbols/config:
- `mlx4_en_moderation_update()` pushes RX/TX CQ moderation settings from `priv->{rx,tx}_{usecs,frames}` into live CQs, with adaptive RX bypass.
- `main_strings`, `mlx4_en_priv_flags`, `mlx4_en_test_names` define the user-visible ethtool stat/test/flag namespace; ordering must stay aligned with the struct field walks in `mlx4_en_get_ethtool_stats()`.
- `bitmap_iterator` plus `priv->stats_bitmap` lets the driver expose only stats valid for the current device/profile/capability mix.
- PTYS translation layer: `ptys2ethtool_map`, `mlx4_en_init_ptys2ethtool_map()`, `ethtool_get_ptys_link_ksettings()`, `mlx4_en_set_link_ksettings()` map firmware protocol bits to ethtool link modes and advertised settings.
- RX flow steering path: `mlx4_en_validate_flow()`, `mlx4_en_ethtool_to_net_trans_rule()`, `mlx4_en_flow_replace()/detach()` convert `ethtool_rxnfc` rules into mlx4 flow-steering specs.

Dependencies/integration:
- Depends heavily on mlx4 firmware/core entry points such as `mlx4_ACCESS_PTYS_REG`, `mlx4_wol_{read,write}`, `mlx4_flow_{attach,detach}`, `mlx4_SET_PORT_general`, `mlx4_get_module_info`.
- Calls back into core netdev lifecycle/helpers from other driver units: `mlx4_en_stop_port()`, `mlx4_en_start_port()`, `mlx4_en_try_alloc_resources()`, `mlx4_en_safe_replace_resources()`, `mlx4_en_fold_software_stats()`, `mlx4_en_update_pfc_stats_bitmap()`.

Risks:
- Stats exposure is tightly coupled to raw struct memory layout via casts like `((unsigned long *)&priv->port_stats)[i]`; field reordering can silently corrupt stat output.
- PTYS and string-table mapping are protocol/ABI sensitive; any mismatch between `main_strings`, `NUM_*_STATS`, and struct layouts breaks userspace observability.
- `mlx4_en_set_link_ksettings()` returns `0` on PTYS query failure after logging, which looks like a likely semantic bug because the setting was not applied.
- RXNFC support is intentionally narrow: only simple IPv4/TCP/UDP/Ether rules with all-0/all-1 masks are accepted.

Study notes:
- This file is the control-plane entry point for most runtime tuning and is the best place to map user-visible knobs to driver internals.
- The private flags currently toggle BlueFlame (`MLX4_EN_PRIV_FLAGS_BLUEFLAME`) and PHV tagging (`MLX4_EN_PRIV_FLAGS_PHV`).

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/en_main.c`
Purpose: module/auxiliary-driver entry point and device-scope lifecycle manager for the mlx4 Ethernet function.

Important symbols/config:
- Module params `udp_rss`, `pfctx`, `pfcrx`, `inline_thold` shape per-device defaults in `mlx4_en_get_profile()`.
- `en_print()` is the shared logging formatter that chooses either netdev name or PCI/port identity depending on registration state.
- `mlx4_en_update_loopback_state()` updates transmit control flags and RX filtering behavior for loopback/selftest/SR-IOV combinations.
- `mlx4_en_probe()` allocates device-wide resources: PD, UAR, MMIO mapping, MR, workqueue, notifier registration, then per-port netdev creation.
- `mlx4_en_remove()` unwinds the same resources and destroys all instantiated port netdevices.

Dependencies/integration:
- Hooks into mlx4 core through the auxiliary bus (`mlx4_en_adrv`), event notifiers, and low-level resource allocators like `mlx4_pd_alloc`, `mlx4_uar_alloc`, `mlx4_mr_alloc`.
- Initializes PTYS-to-ethtool mapping in module init via `mlx4_en_init_ptys2ethtool_map()`; that is required by later ethtool link-mode handling.

Risks:
- Resource setup is staged and partially recoverable; failures after some ports were initialized can leave a partially active device, so cleanup ordering matters.
- Defaults depend on runtime environment (`mlx4_low_memory_profile()`, CPU count, device caps), so behavior differs materially across systems.
- Loopback-state updates modify both software flags and live QP multicast-loopback state under `state_lock`; races here would affect packet filtering/validation.

Study notes:
- This file defines the driver’s device-wide policy defaults; per-port operational logic lives elsewhere.
- `mlx4_en_event()` intentionally defers link changes to workqueue context, avoiding direct state mutation from notifier callbacks.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/en_netdev.c`
Purpose: main netdevice implementation layer. It binds Linux netdev operations to mlx4 port/ring/steering resources and owns most port start/stop/reconfiguration flows.

Important symbols/config:
- `mlx4_netdev_ops` and `mlx4_netdev_ops_master` expose the driver behavior, with PF/master-only VF management ops in the latter.
- `mlx4_en_start_port()` and `mlx4_en_stop_port()` are the core hardware bring-up/teardown paths: RX/TX CQ/ring activation, RSS/drop QP setup, firmware port programming, multicast/unicast steering, queue start/stop.
- Dynamic reconfiguration path: `mlx4_en_try_alloc_resources()`, `mlx4_en_safe_replace_resources()`, `mlx4_en_reset_config()`, `mlx4_xdp_set()`, `mlx4_en_set_channels()`, `mlx4_en_set_ringparam()`.
- RX mode and steering maintenance: `mlx4_en_do_set_rx_mode()`, `mlx4_en_do_multicast()`, `mlx4_en_do_uc_filter()`, plus RFS acceleration machinery under `CONFIG_RFS_ACCEL`.
- Periodic/background tasks: stats update (`mlx4_en_do_get_stats()`), service task (`mlx4_en_service_task()`), restart task, linkstate task.

Dependencies/integration:
- Relies on mlx4 core commands and steering APIs (`mlx4_flow_*`, `mlx4_multicast_*`, `mlx4_register_mac`, `mlx4_INIT_PORT`, `mlx4_CLOSE_PORT`, `mlx4_SET_PORT_*`).
- Bridges to ethtool (`dev->ethtool_ops = &mlx4_en_ethtool_ops`), XDP metadata ops, bonding notifier logic, VLAN APIs, VF APIs, and page/ring allocators defined in other driver files.

Risks:
- Reconfiguration paths stop and restart the port under `state_lock`; failures can leave queues/features changed in software while hardware restart failed.
- `mlx4_en_change_mtu()` returns `0` even if restart fails and only schedules recovery; userspace may see success before the port is healthy.
- Unicast/multicast steering mixes mutexes, RCU, workqueues, and firmware objects; stale registrations or ordering bugs would manifest as packet loss or forced promiscuous mode.
- RX VLAN stripping and RX timestamping are mutually constrained in `mlx4_en_reset_config()`, which is easy to miss when debugging feature toggles.
- XDP enablement may reduce TX ring count to stay under `MAX_TX_RINGS`, changing queue topology as a side effect.

Study notes:
- This is the best file for following the end-to-end lifecycle from `alloc_etherdev_mqs()` through `register_netdev()` to runtime queue operations.
- `mlx4_en_netdev_event()` adds special handling for 2-port bonding, programming virtual-to-physical mappings through mlx4 core bond work.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/en_port.c`
Purpose: firmware mailbox command helpers for port state, VLAN filtering, and hardware statistics collection/aggregation.

Important symbols/config:
- `mlx4_SET_VLAN_FLTR()` serializes `priv->active_vlans` into the firmware mailbox bitset format expected by `MLX4_CMD_SET_VLAN_FLTR`.
- `mlx4_en_QUERY_PORT()` issues `MLX4_CMD_QUERY_PORT` and decodes link state, speed, transceiver type, and autoneg flags into `priv->port_state`.
- `mlx4_en_fold_software_stats()` aggregates per-ring packet/byte counters into `dev->stats` for non-master devices.
- `mlx4_en_DUMP_ETH_STATS()` is the main stats bridge from firmware mailboxes and counter objects into Linux-visible driver stats, including pause/PFC/XDP/per-priority fields.

Dependencies/integration:
- Uses mailbox ABI structs from `en_port.h` and mlx4 command helpers like `mlx4_cmd_box`, `mlx4_get_counter_stats`.
- Its outputs feed ethtool stats, pause stats, link reporting, and netdevice statistics in other files.

Risks:
- Counter decoding is layout-sensitive and endian-sensitive; a wrong field definition in the mailbox structs would corrupt many exported stats.
- `en_stats_adder()` assumes repeated per-priority fields are evenly strided in memory; it relies on the exact C struct layout matching firmware ABI.
- `mlx4_en_QUERY_PORT()` dereferences `mdev->pndev[port]` and assumes the netdev exists for that port.

Study notes:
- This file is mostly firmware ABI translation rather than policy.
- The code deliberately merges firmware counters with software-maintained ring counters, so “device stats” are not purely hardware-originated.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/en_port.h`
Purpose: ABI/header definitions shared by port-control code: VLAN filter mailbox format, link-mode enums, query-port response layout, and the large Ethernet statistics mailbox layout.

Important symbols/config:
- `struct mlx4_set_vlan_fltr_mbox` defines the 128-entry VLAN filter bitmap mailbox.
- `enum mlx4_link_mode` and `MLX4_PROT_MASK()` are the protocol-bit namespace used by PTYS/ethtool translation.
- `struct mlx4_en_query_port_context` describes the firmware response parsed by `mlx4_en_QUERY_PORT()`.
- `struct mlx4_en_stat_out_mbox` is the hardware statistics mailbox schema, including per-priority RX/TX, octet, pause/error, and VLAN/non-VLAN counters.

Dependencies/integration:
- Consumed by `en_port.c` and referenced indirectly by ethtool/PTYS logic elsewhere.
- This header is ABI-critical: it mirrors firmware mailbox memory layouts, not just internal software state.

Risks:
- Field order, widths, and packing semantics must stay exact; even small edits can break command decoding without compiler-visible errors.
- The stats mailbox is very large and repetitive, which invites copy/paste mistakes and makes review of individual counter mappings harder.

Study notes:
- Treat this as a firmware interface contract, not a normal internal header.
- The presence of `novlan` and `loopbk` variants explains later stat aggregation choices in `mlx4_en_DUMP_ETH_STATS()`.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/en_resources.c`
Purpose: low-level queue-pair context construction and a small amount of live QP reconfiguration support.

Important symbols/config:
- `mlx4_en_fill_qp_context()` populates `struct mlx4_qp_context` for RX, TX, and RSS QPs: PD/UAR, queue sizes/strides, scheduler queue, user priority, CQ numbers, VLAN-strip behavior, multicast loopback checks, and VXLAN tunnel receive mode.
- `mlx4_en_change_mcast_lb()` toggles multicast loopback checking on an existing QP through `mlx4_update_qp`.
- `mlx4_en_sqp_event()` is a no-op QP event callback.

Dependencies/integration:
- Called from RX/TX/RSS provisioning code, especially `en_rx.c` when creating RSS QPs.
- Reads live netdev feature state (`NETIF_F_LOOPBACK`, `NETIF_F_HW_VLAN_CTAG_RX`) to encode firmware behavior into QP context bits.

Risks:
- This code writes hardware-facing bitfields directly; mistakes here affect packet delivery semantics rather than just software bookkeeping.
- QP context behavior is capability-conditional (`PORT_REMAP`, `LB_SRC_CHK`, VXLAN mode), so behavior varies across firmware generations.
- `mlx4_en_sqp_event()` silently ignores QP events; if firmware starts delivering meaningful async QP faults here, they will be dropped.

Study notes:
- This file is a narrow but important bridge between high-level driver policy and mlx4 QP ABI.
- The VLAN-strip disable bit in `param3` links netdev feature toggles to actual receive descriptor format.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/en_rx.c`
Purpose: RX fast path plus RX resource provisioning: page-pool-backed ring allocation, NAPI CQ polling, XDP execution, checksum fixups, and RSS QP setup.

Important symbols/config:
- Ring setup path: `mlx4_en_create_rx_ring()`, `mlx4_en_activate_rx_rings()`, `mlx4_en_fill_rx_buffers()`, `mlx4_en_destroy_rx_ring()`, `mlx4_en_deactivate_rx_ring()`.
- Fast path: `mlx4_en_process_rx_cq()` consumes CQEs, runs XDP, performs checksum classification/fixups, builds skb frags, applies VLAN accel, hashes, timestamps, and schedules GRO.
- XDP support: `struct mlx4_en_xdp_buff`, `mlx4_en_xdp_rx_timestamp()`, `mlx4_en_xdp_rx_hash()`, and XDP action handling inside `mlx4_en_process_rx_cq()`.
- Buffer geometry: `mlx4_en_calc_rx_buf()` chooses fragment sizes/strides and enforces the single-page model when XDP TX is active.
- RSS setup: `mlx4_en_config_rss_qp()`, `mlx4_en_config_rss_steer()`, `mlx4_en_release_rss_steer()`, plus `mlx4_en_create_drop_qp()`.

Dependencies/integration:
- Depends on Linux page pool, XDP/BPF, NAPI, GRO, DMA sync helpers, and mlx4 CQ/QP APIs.
- Integrates tightly with port start/stop in `en_netdev.c` and QP context construction in `en_resources.c`.

Risks:
- RX correctness depends on careful ownership and DMA-sync transitions between page pool, XDP, and skb frag assembly; bugs here become data corruption or leaks.
- Manual checksum fixups (`get_fixed_vlan_csum`, `get_fixed_ipv4_csum`, `get_fixed_ipv6_csum`) encode hardware quirks and are easy to regress.
- `mlx4_en_fill_rx_buffers()` may silently reduce actual ring size on allocation pressure; that changes queue depth at runtime.
- XDP mode changes descriptor/page assumptions and forces MTU limits; non-XDP and XDP paths are materially different code paths.
- RSS indirection QP programming uses firmware-specific fields (`base_qpn`, tunnel inner-header hashing, hash function selection), so compatibility depends on caps.

Study notes:
- This is the core receive datapath file.
- The driver uses CQ index-to-descriptor index equivalence instead of reading `cqe->index`, which is a useful implementation detail when reasoning about ring ownership.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx4/en_selftest.c`
Purpose: implements the ethtool self-test backend for interrupts, link, speed, register health, and loopback.

Important symbols/config:
- `mlx4_en_test_registers()` issues `MLX4_CMD_HW_HEALTH_CHECK`.
- `mlx4_en_test_loopback_xmit()` crafts a small ARP-typed frame with a deterministic payload; RX-side validation is performed by `validate_loopback()` in `en_rx.c`.
- `mlx4_en_test_loopback()` enables `priv->validate_loopback`, updates loopback state, transmits the probe, polls for completion, then restores state.
- `mlx4_en_test_interrupts()` checks async interrupt handling and, when possible, each RX completion vector.
- `mlx4_en_ex_selftest()` orchestrates online/offline tests and sets `ETH_TEST_FL_FAILED` if any slot fails.

Dependencies/integration:
- Uses `mlx4_en_QUERY_PORT()` for link/speed tests and `mlx4_en_update_loopback_state()` to reprogram runtime loopback behavior.
- Hooked into ethtool through `mlx4_en_self_test()` in `en_ethtool.c`.

Risks:
- Offline testing is intrusive: it toggles carrier state and sleeps, and loopback testing is only attempted when MTU and firmware capability permit it.
- Loopback success depends on the RX path’s validation branch and work already configured by normal port bring-up.
- Interrupt testing differs in MSI-X vs non-MSI-X and slave vs non-slave configurations, so coverage is capability-dependent.

Study notes:
- The selftest path reuses production datapath/state machinery rather than a separate diagnostic transport.
- The visible test-name ordering must stay aligned with `mlx4_en_test_names` and the result buffer layout.
