## `sources/bpf-next/drivers/net/ethernet/broadcom/bnx2x/bnx2x_main.c`

This chunk covers late lifecycle, recovery, hardware discovery, firmware loading, PCI/netdev registration, PTP timestamping, VLAN/multicast filtering, SR-IOV/VF setup hooks, and CNIC/iSCSI/FCoE integration for the Broadcom `bnx2x` Ethernet driver.

**Purpose and Integration Role**

The code is central driver glue between Linux networking/PCI subsystems and Broadcom NetXtreme II hardware/firmware. It implements device open/close, PCI probe/remove/shutdown, PCI error recovery, firmware validation/loading, hardware capability discovery, Rx/Tx filter programming, VLAN handling, PTP hardware clock support, and CNIC storage offload registration.

Important integration points include:

- `bnx2x_netdev_ops`: wires the driver into Linux `net_device_ops`.
- `bnx2x_pci_driver`: PCI driver registration with probe/remove/shutdown, PM, SR-IOV, and EEH/AER recovery handlers.
- `module_init(bnx2x_init)` / `module_exit(bnx2x_cleanup)`: creates workqueues and registers/unregisters the PCI driver.
- `bnx2x_func_sp_drv`: callback table used by function state-machine/slowpath code for hardware init/reset and firmware lifecycle.
- CNIC callbacks exposed through `bnx2x_cnic_probe()` for iSCSI/FCoE offload consumers.

**Important Symbols and Configuration**

Major lifecycle functions:

- `bnx2x_chip_cleanup()`: unload cleanup sequence; drains Tx queues, deletes MAC/VLAN/mcast filters, stops queues, stops PTP, disables interrupts/NAPI, resets hardware, reports unload completion to MCP.
- `bnx2x_open()` / `bnx2x_close()`: netdev open/stop paths, including parity recovery before load.
- `bnx2x_init_one()` / `bnx2x_remove_one()` / `__bnx2x_remove()` / `bnx2x_shutdown()`: PCI probe/remove/shutdown flows.
- `bnx2x_init_dev()` and `bnx2x_init_bp()`: PCI resources, BAR mappings, feature flags, work items, hwinfo, memory allocation, previous-driver cleanup, DCBX, CoS/MSI-X minima.

Recovery/reset path:

- `bnx2x_process_kill()`, `bnx2x_process_kill_chip_reset()`, `bnx2x_leader_reset()`, `bnx2x_parity_recover()`, `bnx2x_recovery_failed()`.
- Uses leader locks, MCP coordination, reset-global state, IGU pending write polling, “close gates” hardware sequencing, and delayed work retry through `sp_rtnl_task`.

Previous-driver/UNDI cleanup:

- `bnx2x_prev_unload()`, `bnx2x_prev_unload_common()`, `bnx2x_prev_unload_uncommon()`.
- Tracks cleaned paths in global `bnx2x_prev_list` protected by `bnx2x_prev_sem`.
- Handles UNDI detection via DORQ state, BRB draining, MAC Rx shutdown/restoration, FLR attempts, AER/EEH marking.

Hardware discovery:

- `bnx2x_get_common_hwinfo()`: chip id/revision, port mode, shared memory, bootcode version, WoL support, feature flags.
- `bnx2x_get_hwinfo()`: interrupt block mode, IGU CAM, MF mode, OVLAN, port/MAC/CNIC info.
- `bnx2x_get_port_hwinfo()`, `bnx2x_link_settings_supported()`, `bnx2x_link_settings_requested()`: PHY, speed capability, advertising, EEE, MDIO setup.
- `bnx2x_get_mac_hwinfo()` / `bnx2x_get_cnic_mac_hwinfo()`: primary, physical-port, iSCSI, and FCoE MAC derivation.

Firmware path:

- `bnx2x_init_firmware()`: selects firmware file by chip generation, falls back to older v15 firmware, validates version, allocates converted init arrays.
- `bnx2x_check_firmware()`: validates section bounds, init-op offsets, and firmware version.
- `bnx2x_prep_ops()`, `bnx2x_prep_iro()`, `be16_to_cpu_n()`, `be32_to_cpu_n()`: convert firmware binary structures from big-endian packed format.

Filtering and netdev operations:

- `bnx2x_set_rx_mode_inner()`: promisc/allmulti/normal mode, PF vs VF handling, mcast/uc programming.
- `bnx2x_set_mc_list*()`, `bnx2x_set_uc_list()`: multicast/unicast MAC programming.
- `bnx2x_vlan_rx_add_vid()`, `bnx2x_vlan_rx_kill_vid()`, `bnx2x_vlan_configure()`: software VLAN registry and hardware VLAN filter credits.
- `bnx2x_features_check()`: disables GSO when firmware header-length limits may be exceeded; chains VLAN/VXLAN feature checks.
- UDP tunnel offload via `bnx2x_udp_tunnels`, `bnx2x_udp_tunnel_sync()`, `bnx2x_udp_port_update()`.

PTP/time stamping:

- `bnx2x_register_phc()`, `bnx2x_init_ptp()`, `bnx2x_configure_ptp()`, `bnx2x_disable_ptp()`, `bnx2x_stop_ptp()`.
- `bnx2x_hwtstamp_set()` / `bnx2x_hwtstamp_get()` implement timestamp ioctl plumbing.
- `bnx2x_configure_ptp_filters()` maps Linux `HWTSTAMP_*` filters to NIG PTP rule/param masks.
- `bnx2x_ptp_task()` completes Tx timestamping asynchronously from hardware timestamp buffers.
- `bnx2x_set_rx_ts()` applies Rx hardware timestamps.
- `bnx2x_cyclecounter_read()` bridges PHC registers into Linux `cyclecounter`/`timecounter`.

CNIC/storage offload:

- `bnx2x_cnic_probe()`, `bnx2x_register_cnic()`, `bnx2x_unregister_cnic()`.
- `bnx2x_cnic_sp_queue()` / `bnx2x_cnic_sp_post()` manage CNIC KWQ/SPQ submission and credits.
- `bnx2x_drv_ctl()` handles CNIC driver control commands for context-table writes, SPQ credits, iSCSI L2 start/stop, ULP register/unregister, and storage-only OS driver state.
- `bnx2x_get_fc_npiv()` reads FC-NPIV table from NVRAM and copies WWPN/WWNN entries.

**Dependencies**

This chunk depends heavily on kernel subsystems and driver-local infrastructure:

- Linux PCI APIs: `pci_enable_device`, `pci_request_regions`, `pci_ioremap_bar`, `pci_register_driver`, PCI error handlers, MSI-X config.
- Linux netdev APIs: `alloc_etherdev_mqs`, `register_netdev`, `netif_running`, `netif_carrier_off`, VLAN/mcast/uc address helpers, `net_device_ops`.
- Firmware loader: `request_firmware`, `release_firmware`.
- PTP/timecounter APIs: `ptp_clock_register`, `timecounter_*`, `cyclecounter`, `skb_tstamp_tx`.
- Workqueues/timers/locking: delayed work, single-thread workqueues, RTNL, spinlocks, mutexes, semaphores, RCU, memory barriers.
- Driver-local macros/register helpers: `REG_RD`, `REG_WR`, `SHMEM_RD`, `MF_CFG_RD`, chip predicates, ramrod/state-machine helpers, MCP firmware commands, queue/MAC/VLAN objects.

**Risks and Fragile Areas**

- Reset/recovery ordering is highly hardware-sensitive. Comments explicitly call out ordering around PXP/QM reset, gate closing, MCP reset preparation, and IGU pending writes.
- Many flows depend on MCP/shared-memory validity. Reads returning `0xffffffff` are treated as PCI error state; missing or stale MCP state can abort probe/recovery.
- `bnx2x_prev_unload()` has complex synchronization around global path cleanup, AER marking, UNDI residue, FLR support, and MCP unload responses.
- PTP teardown ordering matters: `bnx2x_stop_ptp()` must run after Tx queues drain and after function stop ramrod because firmware may still access PTP registers.
- Firmware parsing does bounds checks, but helper conversion assumes lengths are aligned to expected element sizes.
- VLAN filtering can fall back to “accept any VLAN” when hardware credits are exhausted.
- CNIC SPQ/KWQ logic is credit-sensitive and mixes L2/L5/common ramrods; incorrect credit accounting can stall or overrun queues.
- Several paths rely on RTNL, netif address locks, spinlocks, RCU, and memory barriers; study lock context before modifying.

**Study Notes**

Read this chunk as the driver’s orchestration layer rather than packet datapath. The key pattern is: Linux subsystem event arrives, driver translates it into hardware register writes, MCP mailbox commands, or slowpath “ramrod” state transitions.

For debugging or learning, trace these paths first:

1. Probe: `bnx2x_init_one()` → `bnx2x_init_dev()` → `bnx2x_init_bp()` → `bnx2x_get_hwinfo()` → `register_netdev()`.
2. Interface up/down: `bnx2x_open()` → `bnx2x_nic_load()` and `bnx2x_close()` → `bnx2x_nic_unload()` / `bnx2x_chip_cleanup()`.
3. Recovery: `bnx2x_sp_rtnl_task()` → `bnx2x_parity_recover()` → `bnx2x_leader_reset()` → `bnx2x_process_kill()`.
4. PTP: `bnx2x_hwtstamp_set()` → `bnx2x_configure_ptp_filters()` plus Tx completion via `bnx2x_ptp_task()`.
5. Storage offload: `bnx2x_cnic_probe()` → `bnx2x_register_cnic()` → `bnx2x_drv_ctl()` / `bnx2x_cnic_sp_queue()`.

This is partial-file coverage; referenced helpers such as `bnx2x_nic_load`, `bnx2x_func_state_change`, queue state operations, and register definitions are not visible here.
