## `sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_main.c`

Partial view of the main Intel `ixgbe` PF Ethernet driver implementation. This chunk covers device identification, module parameters, PCI/register access safety, interrupt/NAPI paths, Tx/Rx descriptor management, XDP/AF_XDP integration, RSS/DCB/SR-IOV/VLAN/Flow Director setup, link/watchdog service work, reset/open/close/suspend paths, statistics, and much of Tx offload preparation.

Important symbols and configuration:
- Module/device identity: `ixgbe_driver_name`, `ixgbe_pci_tbl`, `MODULE_DEVICE_TABLE`, `MODULE_IMPORT_NS("LIBIE_FWLOG")`.
- Module params: `max_vfs` under `CONFIG_PCI_IOV`, `allow_unsupported_sfp`, `debug`.
- Global work/state: `ixgbe_wq`, `ixgbe_xdp_locking_key`, adapter state bits such as `__IXGBE_DOWN`, `__IXGBE_RESETTING`, `__IXGBE_SERVICE_SCHED`.
- Hardware families handled throughout: `82598`, `82599`, `X540`, `X550`, `X550EM_*`, and `e610`, often with register-layout-specific branches.
- Core entry points visible: `ixgbe_open`, `ixgbe_close`, `ixgbe_up`, `ixgbe_down`, `ixgbe_reset`, `ixgbe_reinit_locked`, `ixgbe_change_mtu`, `ixgbe_poll`, `ixgbe_update_stats`.
- Descriptor resources: `ixgbe_setup_tx_resources`, `ixgbe_setup_rx_resources`, `ixgbe_free_*_resources`, `ixgbe_configure_tx_ring`, `ixgbe_configure_rx_ring`.
- Packet paths: `ixgbe_clean_tx_irq`, `ixgbe_clean_rx_irq`, `ixgbe_process_skb_fields`, `ixgbe_run_xdp`, `ixgbe_tx_map`, `ixgbe_tso`, `ixgbe_tx_csum`.
- Service/watchdog: `ixgbe_service_task`, `ixgbe_service_timer`, `ixgbe_watchdog_subtask`, SFP/media/firmware/overtemp subtasks.
- Interrupts: MSI-X setup via `ixgbe_configure_msix`, queue handlers `ixgbe_msix_clean_rings`, other-cause handler `ixgbe_msix_other`, legacy/MSI handler `ixgbe_intr`.
- Feature setup: RSS key/RETA/MRQC, DCB, SR-IOV virtualization, VLAN filtering/promisc, Flow Director restore/reinit, DCA, UDP tunnel offload, IPsec restore hooks, PTP hooks, FCoE conditional paths.

Dependencies:
- Linux networking, PCI, NAPI, DMA, XDP/BPF, AF_XDP, VLAN, macvlan, DCB, UDP tunnel, VXLAN/Geneve, PTP, IPsec, devlink/fwlog-related infrastructure.
- Local driver headers provide register constants, hardware ops, descriptor layouts, rings, adapter state, E610 ACI support, SR-IOV mailbox/VF helpers, Tx/Rx helpers, and devlink integration.
- Many behaviors are conditional on kernel config macros: `CONFIG_PCI_IOV`, `CONFIG_IXGBE_DCA`, `CONFIG_IXGBE_DCB`, `IXGBE_FCOE`.

Integration role:
- This file is the central orchestration layer between Linux `net_device` operations, PCI lifecycle, hardware register programming, queue allocation, interrupt delivery, and packet I/O.
- It delegates silicon-specific operations through `hw->mac.ops`, `hw->phy.ops`, and related hardware operation tables initialized from `ixgbe_info_tbl`.
- It bridges fast-path packet processing with slow-path service work: interrupts/NAPI clean rings, while service work handles resets, link changes, SFP polling, firmware events, statistics, Flow Director recovery, and watchdog hang detection.

Risks and sharp edges:
- Heavy register access requires careful device-removal handling; `ixgbe_read_reg`, PCI config reads, and `ixgbe_removed()` checks prevent all-ones reads from becoming unsafe.
- Tx/Rx descriptor lifecycle is DMA-sensitive: ordering barriers (`dma_rmb`, `wmb`, `smp_rmb`) and delayed unmapping are correctness-critical.
- XDP paths share hardware Tx rings and may need `ixgbe_xdp_locking_key` when CPUs exceed XDP queues.
- Reset paths are broad and stateful; races are managed with state bits, `rtnl_lock`, service scheduling, NAPI disable, IRQ sync, and timers.
- SR-IOV and malicious driver detection paths can disable VF links after repeated hangs or bad behavior, especially on E610/82599-specific paths.
- VLAN promisc/VMDq/SR-IOV interaction is subtle: VFTA/VLVF/VLVFB programming must preserve VF pool filters while changing PF behavior.
- Feature behavior varies significantly by MAC generation; register assumptions must stay guarded by `hw->mac.type`.

Study notes:
- Read this file as three layers: lifecycle/control plane, queue/interrupt setup, and packet fast path.
- For packet receive, follow `ixgbe_poll` → `ixgbe_clean_rx_irq` → XDP or SKB construction → `ixgbe_process_skb_fields` → GRO.
- For transmit, follow netdev xmit code in the later/unseen part into `ixgbe_tso`, `ixgbe_tx_csum`, `ixgbe_tx_map`, then cleanup in `ixgbe_clean_tx_irq`.
- For reset/open/close behavior, trace `ixgbe_open`/`ixgbe_close`, then `ixgbe_up`/`ixgbe_down`, then `ixgbe_configure`.
- Hardware support is table-driven at probe time, but most runtime behavior still branches on `hw->mac.type`; those branches are essential ABI/hardware-contract documentation.
