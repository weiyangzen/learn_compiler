# Research: sources/bpf-next/drivers/net/ethernet/sfc/falcon/efx.c

Source group: `group-002638-db78b025c8aa`
Grouped report: `Docs/researches/groups/group-002638-db78b025c8aa_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/falcon/efx.c`
Purpose: main Falcon driver implementation. It owns module init/exit, PCI probe/remove, netdevice lifecycle, NAPI/event queues, channel/queue setup, port/MAC/PHY control, interrupt selection, reset and recovery flows, suspend/resume, and high-level stats maintenance.

Important symbols/configuration:
- Global/module parameters:
  - `ef4_separate_tx_channels`, `rss_cpus`, `phy_flash_cfg`, `irq_adapt_low_thresh`, `irq_adapt_high_thresh`, `debug`, `interrupt_mode`.
  - `rx_irq_mod_usec`, `tx_irq_mod_usec`, `ef4_monitor_interval`.
- User-visible string tables:
  - `ef4_loopback_mode_names[]`, `ef4_reset_type_names[]`.
- Event/NAPI pipeline:
  - `ef4_process_channel()`, `ef4_poll()`, `ef4_probe/init/start/stop/fini/remove_eventq()`.
- Channel/queue lifecycle:
  - `ef4_alloc_channel()`, `ef4_copy_channel()`, `ef4_probe_channel()`, `ef4_probe_channels()`, `ef4_realloc_channels()`.
- Datapath control:
  - `ef4_start_datapath()`, `ef4_stop_datapath()`.
- Port/MAC/PHY:
  - `ef4_link_status_changed()`, `ef4_mac_reconfigure()`, `__ef4_reconfigure_port()`, `ef4_probe/init/start/stop/fini/remove_port()`.
- Interrupt strategy:
  - `ef4_probe_interrupts()`, `ef4_enable/disable/soft_enable/soft_disable_interrupts()`, `ef4_set_channels()`.
- Reset/recovery:
  - `ef4_reset_down()`, `ef4_reset_up()`, `ef4_reset()`, `ef4_schedule_reset()`, `ef4_reset_work()`, `ef4_try_recovery()`.
- PCI/netdev integration:
  - `ef4_pci_probe()`, `ef4_pci_remove()`, `ef4_register_netdev()`, `ef4_net_open()`, `ef4_net_stop()`, `ef4_watchdog()`, `ef4_change_mtu()`, `ef4_set_features()`.

Dependencies:
- Strongly depends on type-specific ops in `efx->type` and `efx->phy_op`; this file is orchestration rather than hardware-detail implementation.
- Uses helpers from `nic.*`, `selftest.*`, RX/TX queue files, filter subsystem, MTD support, Linux PCI/netdevice/NAPI/power-management APIs.
- Compile-time feature gates include `CONFIG_SFC_FALCON_MTD`, `CONFIG_RFS_ACCEL`, `CONFIG_EEH`.

Integration role:
- This is the top-level control plane for the Falcon driver.
- It connects kernel subsystems to Falcon-specific hardware backends: PCI binds to `ef4_pci_driver`, netdevice ops to `ef4_netdev_ops`, ethtool to `ef4_ethtool_ops`, PM/error recovery to `ef4_pm_ops` and `ef4_err_handlers`.
- It also defines sequencing rules for bringing hardware up/down cleanly and preserving filter/port state across reset.

Risks:
- Concurrency and ordering are central: state transitions rely on RTNL, `mac_lock`, `stats_lock`, `filter_sem`, workqueues, timers, and interrupt/NAPI synchronization.
- Reset paths are intricate; partial failures can disable the NIC (`STATE_DISABLED`) and depend on method scope semantics from `enum reset_type`.
- `ef4_realloc_channels()` performs live channel cloning/swapping and rollback; this is a high-complexity path for queue resizing.
- Interrupt mode fallback changes queue/channel topology dynamically, so code consuming `n_channels`, `n_rx_channels`, `n_tx_channels`, and `tx_channel_offset` must remain consistent.
- PM and PCI error recovery reuse reset/startup flows; regressions here can strand the device in recovery or disabled states.

Study notes:
- Read this file as the lifecycle state machine for the driver.
- Follow `efx->type` and `efx->phy_op` method calls to see which logic is generic orchestration versus hardware-specific implementation.
- The channel/eventq/NAPI sections are the clearest entry point for understanding the runtime datapath.
- The reset and probe/remove sequences are the key reliability paths.
