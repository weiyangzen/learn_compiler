# Chunk Research: chunk_19f102d7487f_0001

Source path: `sources/linux/drivers/net/ethernet/intel/ixgbe/ixgbe_main.c`
Line range: 1-9245

## Scope

This chunk is the first and largest slice of the Intel ixgbe main driver source. It starts at the module header, includes the PCI ID table, most runtime datapath and lifecycle code, and ends at the `#ifdef IXGBE_FCOE` gate immediately before the FCoE queue-selection and public transmit frame path. It does not include the later `net_device_ops` table definition, probe/remove/module registration, traffic-control handlers after the xmit path, XDP setup entry points, PCI error recovery, or module init/exit.

The visible code is executable driver logic rather than declarations only. It covers:

- Device identity and module parameters.
- MMIO and PCI config access with surprise-removal detection.
- Debug dumping, hardware ownership, interrupt-vector setup, IRQ handlers, NAPI polling, and interrupt moderation.
- Tx/Rx descriptor setup, allocation, cleanup, DMA mapping/unmapping, XDP receive actions, AF_XDP hooks, checksums, VLAN, RSC, RSS, Flow Director ATR, DCB, SR-IOV, macvlan offload, PTP touchpoints, IPsec touchpoints, FCoE conditional touchpoints, and firmware async event handling.
- Open/close, suspend/resume/shutdown helpers, reset/down/up sequencing, statistics, watchdog/service-task subtasks, and transmit offload descriptor construction through `ixgbe_atr()`.

## APIs And Entry Points

Visible global data and module contracts:

- `ixgbe_driver_name`, `ixgbe_driver_string`, `ixgbe_default_device_descr`, `ixgbe_copyright`, and `ixgbe_overheat_msg` identify the driver and user-facing messages.
- `ixgbe_info_tbl[]` maps board enum values to per-MAC `ixgbe_info` objects supplied by other ixgbe files.
- `ixgbe_pci_tbl[]` exposes supported Intel PCI device IDs from 82598 through E610 and is exported through `MODULE_DEVICE_TABLE`.
- Module parameters include `max_vfs` under `CONFIG_PCI_IOV`, `allow_unsupported_sfp`, and `debug`.
- `DEFINE_STATIC_KEY_FALSE(ixgbe_xdp_locking_key)` is exported and used to gate locking for shared XDP Tx rings when CPU count exceeds available XDP queues.
- `ixgbe_wq` is the global service workqueue, allocated outside this chunk.

Visible non-static functions form internal cross-file APIs for the ixgbe driver:

- Register and PCI access: `ixgbe_read_reg()`, `ixgbe_read_pci_cfg_word()`, `ixgbe_write_pci_cfg_word()`.
- Interrupt/NAPI helpers: `ixgbe_irq_rearm_queues()`, `ixgbe_write_eitr()`, `ixgbe_poll()`.
- Ring stats and buffer handling: `ixgbe_update_tx_ring_stats()`, `ixgbe_update_rx_ring_stats()`, `ixgbe_alloc_rx_buffers()`, `ixgbe_process_skb_fields()`, `ixgbe_rx_skb()`, `ixgbe_cleanup_headers()`.
- Ring configuration/resources: `ixgbe_configure_tx_ring()`, `ixgbe_configure_rx_ring()`, `ixgbe_setup_tx_resources()`, `ixgbe_setup_rx_resources()`, `ixgbe_free_tx_resources()`, `ixgbe_free_rx_resources()`.
- RSS/VLAN/MAC filter helpers: `ixgbe_rss_indir_tbl_entries()`, `ixgbe_store_key()`, `ixgbe_store_reta()`, `ixgbe_update_pf_promisc_vlvf()`, `ixgbe_add_mac_filter()`, `ixgbe_del_mac_filter()`, `ixgbe_set_rx_mode()`, and conditionally `ixgbe_full_sync_mac_table()`.
- Lifecycle operations: `ixgbe_open()`, `ixgbe_close()`, `ixgbe_reinit_locked()`, `ixgbe_up()`, `ixgbe_down()`, `ixgbe_reset()`, `ixgbe_disable_rx()`, `ixgbe_disable_tx()`, `ixgbe_update_stats()`.

Visible static entry points are intended for later operation tables or kernel callbacks:

- `ixgbe_tx_timeout()` and `ixgbe_change_mtu()` are netdev operation callbacks referenced by the later `ixgbe_netdev_ops`.
- `ixgbe_resume()`, `ixgbe_suspend()`, and `ixgbe_shutdown()` are PM/shutdown callbacks referenced by later PCI driver structures.
- `ixgbe_intr()`, `ixgbe_msix_other()`, and `ixgbe_msix_clean_rings()` are IRQ handlers registered by `ixgbe_request_irq()`.
- `ixgbe_service_timer()`, `ixgbe_service_task()`, and `ixgbe_recovery_service_task()` are delayed/asynchronous maintenance paths.
- `ixgbe_udp_tunnel_sync()` is exposed through `udp_tunnel_nic_info` instances for VXLAN/Geneve port programming.

## Control Flow

Initialization/open sequence visible in this chunk:

1. `ixgbe_sw_init()` fills `adapter->hw` IDs from PCI config, calls the board-specific `get_invariants()`, allocates static flow tables, MAC table, RSS key, and AF_XDP queue bitmap, sets feature flags by MAC type, initializes locks and DCB/IPsec state, applies module-parameter VF checks, default flow-control and ring sizes, EEPROM params, `__IXGBE_DOWN`, and possibly enables the XDP locking static key.
2. `ixgbe_open()` rejects test mode, marks carrier down, allocates all Tx and Rx descriptor resources, configures hardware through `ixgbe_configure()`, requests IRQs, publishes real queue counts to netdev, initializes PTP, completes hardware bring-up, resets UDP tunnel offload state, and performs extra E610 link setup.
3. `ixgbe_configure()` programs packet buffers, DCB, virtualization, Rx mode/VLANs, IPsec restore, Flow Director init/restore, DCA/FCoE when compiled, then Tx/Rx rings and macvlan forwarding.
4. `ixgbe_up_complete()` takes hardware ownership, configures GPIE and MSI-X/MSI/legacy interrupts, powers optics/PHY, clears `__IXGBE_DOWN`, enables NAPI, configures SFP or non-SFP link, clears/enables interrupts, starts service timer, clears VF stats, sets PF reset-done, and notifies VFs.

Runtime receive flow:

1. Queue interrupts schedule `ixgbe_poll()` via NAPI.
2. `ixgbe_poll()` cleans Tx rings first, then splits Rx budget across Rx rings. AF_XDP rings are handed to zero-copy helpers outside this chunk; normal rings use `ixgbe_clean_rx_irq()`.
3. `ixgbe_clean_rx_irq()` refills descriptors in batches, reads writeback length, orders descriptor reads with `dma_rmb()`, gets/syncs the page buffer, optionally runs XDP, builds or extends an skb, handles multi-descriptor frames/RSC, validates headers, populates checksum/RSS/VLAN/PTP/IPsec/protocol fields, optionally performs FCoE DDP, and submits the skb through GRO.
4. XDP actions may drop, redirect, or transmit through `ixgbe_xmit_xdp_ring()` and `ixgbe_xdp_ring_update_tail_locked()`, both defined later/outside this range.

Runtime transmit and completion flow visible in this chunk:

1. The public skb xmit entry point is just after this chunk, but this chunk contains the descriptor work it relies on.
2. `ixgbe_tso()` prepares context descriptors for TCP/UDP GSO, adjusts IPv4/IPv6 and L4 checksum fields, encodes MSS/L4 length/header length, and passes IPsec metadata into `ixgbe_tx_ctxtdesc()`.
3. `ixgbe_tx_csum()` validates checksum offload type, falls back to `skb_checksum_help()` for unsupported offsets, encodes VLAN/MAC/IP/L4 context, and emits a context descriptor.
4. `ixgbe_tx_map()` maps linear and fragmented skb data to DMA descriptors, splits segments larger than `IXGBE_MAX_DATA_PER_TXD`, records `next_to_watch`, updates BQL and timestamps, advances `next_to_use`, maybe stops the subqueue, and rings the doorbell when needed. On DMA error it unwinds mappings and frees the skb.
5. `ixgbe_clean_tx_irq()` walks completed packets by `next_to_watch`, unmaps DMA, frees skb/XDP frames, updates ring and q-vector stats, wakes stopped subqueues, and invokes Tx hang detection/reset when progress stalls.
6. `ixgbe_atr()` samples eligible TCP IPv4/IPv6 flows, handles recognized VXLAN/Geneve encapsulation, constructs Flow Director ATR hash inputs with inverted ports/addresses for Rx steering, and programs a signature filter.

Interrupt and service-task flow:

- `ixgbe_configure_msix()` maps queue vectors and "other" causes through IVAR/EITR/EIAC. MSI/legacy uses `ixgbe_configure_msi_and_legacy()`.
- Queue MSI-X interrupts call `ixgbe_msix_clean_rings()`, while non-queue causes call `ixgbe_msix_other()`. Legacy/MSI calls `ixgbe_intr()`.
- Non-queue IRQs handle link status, mailbox, firmware events, PHY interrupts, ECC reset requests, Flow Director full events, SFP events, overtemperature, fan failure, and PTP PPS before re-enabling interrupts.
- `ixgbe_service_task()` is the central deferred maintenance dispatcher. It handles surprise removal, firmware fatal/recovery states, E610 async firmware events/media checks, reset requests, PHY/SFP/link/overtemp/watchdog/FDIR/hang/PTP subtasks, then clears `__IXGBE_SERVICE_SCHED`.
- `ixgbe_service_timer()` periodically queues the service task, polling faster when link update is pending.

Down/reset/close flow:

- `ixgbe_reinit_locked()` serializes with `__IXGBE_RESETTING`, forces link down for firmware PHY, calls `ixgbe_down()`, waits for SR-IOV VFs, calls `ixgbe_up()`, refreshes E610 firmware version, and clears resetting state.
- `ixgbe_down()` sets `__IXGBE_DOWN`, stops netdev queues/carrier, disables Rx and interrupts, disables NAPI, stops service timer, marks VFs inactive, disables Tx, resets hardware if PCI channel is online, powers down optics, cleans Tx/Rx rings, and disables E610 link-status events.
- `ixgbe_reset()` serializes SFP init, clears SFP/link flags, calls `hw->mac.ops.init_hw()`, flushes software MAC filters, restores default RAR/SAN pool, resets PTP if active, and powers PHY based on netdev/WoL state.
- `ixgbe_close()` stops PTP, calls `ixgbe_close_suspend()` when present, frees Flow Director filters, and releases hardware control.
- Suspend/shutdown paths detach netdev, close if running, clear interrupt scheme outside this chunk, configure wake filters, set D3 wake state, and manage PCI power.

## State And Data Effects

Adapter state bits are the central synchronization contract:

- `__IXGBE_DOWN`, `__IXGBE_REMOVING`, `__IXGBE_SERVICE_SCHED`, `__IXGBE_SERVICE_INITED`, `__IXGBE_RESET_REQUESTED`, `__IXGBE_RESETTING`, `__IXGBE_IN_SFP_INIT`, `__IXGBE_DISABLED`, `__IXGBE_TESTING`, and PTP state bits control scheduling, reset/down exclusion, SFP serialization, and PM behavior.
- Ring state bits include hang-check arming, FDIR init done, XPS init done, Rx FCoE, Rx 3K buffers, build-skb mode, RSC enabled, and UDP zero-checksum erratum handling.
- Feature flags in `adapter->flags` and `flags2` drive SR-IOV, DCB, DCA, FCoE, Flow Director, RSC, temp/fan sensors, SFP detection, VLAN promiscuous mode, EEE, firmware events, firmware rollback/API mismatch, and no-media handling.

Hardware state effects:

- MMIO writes configure interrupt masks/causes, IVAR/EITR/EIAC/GPIE, descriptor base/len/head/tail registers, SRRCTL/RXDCTL/TXDCTL, RXCTRL/DMATXCTL/RDRXCTL/RFCTL/MRQC/MTQC/RETA/RSS key, VLAN VFTA/VLVF/VLVFB, MAC RAR filters, VMDq/SR-IOV registers, Flow Director tables, packet buffer thresholds, VXLAN/Geneve ports, wake registers, and flow-control thresholds.
- PCI config reads are used for parent-bus link information, completion timeout, VF error status, and removal detection. PCI writes are wrapped by removal checks.
- Firmware/PHY operations are abstracted through `hw->mac.ops`, `hw->phy.ops`, EEPROM ops, ACI event helpers, and E610 link-status event configuration.

Software-owned ring state:

- Tx rings maintain descriptor memory, DMA address, `tx_buffer_info`, `next_to_use`, `next_to_clean`, BQL queue state, ATR sampling counters, queue/reg indices, and XSK/XDP metadata.
- Rx rings maintain descriptor memory, `rx_buffer_info`, `next_to_use`, `next_to_clean`, `next_to_alloc`, page recycling bias, XDP rxq info, XSK pool binding, buffer size/offset, RSC counters, and per-ring error/stat counters.
- RX page recycling relies on page refcount biasing, DMA sync for CPU/device ownership, and delayed unmapping for chained first buffers.
- TX mapping relies on `next_to_watch` as completion anchor and memory barriers before publishing descriptors to hardware.

Netdev-visible state:

- Queue counts are published with `netif_set_real_num_tx_queues()` and `netif_set_real_num_rx_queues()`.
- Carrier and queues are driven by watchdog link transitions and down/up flows.
- `netdev->features` controls VLAN strip/filter, RXALL, RXCSUM, RXHASH, and other offload paths.
- `netdev->stats` is updated from ring stats and hardware counters; VF stats are maintained separately with saved reset counters.
- MAC/VLAN multicast/unicast filters are synchronized into hardware and may force promiscuous mode when hardware tables are exhausted.

## Dependencies

Local ixgbe headers provide almost all hardware-specific definitions and helper macros: `ixgbe.h`, `ixgbe_common.h`, `ixgbe_e610.h`, `ixgbe_dcb_82599.h`, `ixgbe_mbx.h`, `ixgbe_phy.h`, `ixgbe_sriov.h`, `ixgbe_model.h`, `ixgbe_txrx_common.h`, and `devlink/devlink.h`.

External Linux subsystems used directly in this chunk include:

- PCI/PM/MSI-X and PCIe config helpers.
- netdev, NAPI, GRO, BQL, VLAN, macvlan, bridge mode, multicast/unicast address sync, queue affinity/XPS, carrier and subqueue APIs.
- DMA mapping/coherent allocation, page allocation/refcounting, vmalloc, NUMA node selection, memory barriers, timers, workqueues, spinlocks/mutexes, bitops, jiffies, and RCU synchronization.
- XDP/BPF redirect, XDP frame conversion, AF_XDP zero-copy hooks, static keys, and XDP rxq memory models.
- UDP tunnel offload, VXLAN/Geneve packet parsing, MPLS protocol checks, IPv4/IPv6/TCP/UDP/SCTP checksum helpers, and skb GSO/checksum APIs.
- DCB/PFC/ETS conditionally, DCA conditionally, FCoE conditionally, PTP hooks, IPsec hooks, SR-IOV/VF mailbox/spoof/MDD helpers, and libie firmware logging for E610.

Important out-of-chunk ixgbe functions called here include queue allocation/interrupt-scheme helpers, VF management, mailbox tasks, Flow Director primitive writers, IPsec restore/Rx/init functions, PTP functions, XSK zero-copy functions, XDP transmit functions, E610 ACI/link helpers, devlink firmware-version refresh, and the eventual public xmit/netdev/probe/remove code later in the same file.

## Risks And Invariants

- Surprise removal handling is pervasive. Any new MMIO/PCI access must respect `ixgbe_removed()`, `ixgbe_check_remove()`, and `ixgbe_check_cfg_remove()` patterns or it may touch a removed device.
- Descriptor ownership depends on barriers: Rx descriptor writeback is ordered by `dma_rmb()`, descriptor publication to hardware uses `wmb()`, and Tx completion publication relies on setting `next_to_watch` only after descriptors are fully written.
- Ring cleanup must mirror mapping paths exactly. Tx DMA unwind distinguishes the first linear mapping from page frags, while Rx cleanup must handle delayed first-frag unmapping, `page_released`, AF_XDP pools, and pagecnt bias.
- Reset/down/open sequencing is tightly coupled to netdev queues, NAPI, IRQ masks, service timer, VF state, PTP, PHY power, and E610 link events. Reordering can cause stale interrupts, dev watchdog false positives, dangling DMA mappings, or VF/PF mailbox failures.
- Tx hang detection is deliberately two-stage and is cleared by pause/PFC XOFF receipt to avoid false positives. Changes to stats, PFC handling, or Tx cleanup can alter reset behavior.
- SR-IOV and VMDq affect queue/register layout, VLAN filtering, RETA programming, RX drop enable, MTQC/MRQC mode, VF enable registers, and malicious-driver detection. Assumptions valid for PF-only mode are not safe when `num_vfs` is nonzero.
- XDP mode constrains MTU and Rx buffer layout. `ixgbe_change_mtu()` enforces `ixgbe_max_xdp_frame_size()`, and Rx ring setup must register the correct XDP memory model before buffer allocation.
- Hardware generation branches are frequent. 82598, 82599, X540, X550, X550EM, x550em_a, and E610 often require different registers, enable polling behavior, temp/SFP events, RSS table sizes, RSC behavior, DCA support, link-event handling, and firmware checks.
- FCoE, DCB, DCA, PCI_IOV, and IPsec compile-time options create large conditional surfaces. A build without those options has different exported/static APIs and state transitions.
- The visible firmware rollback diagnostic appears to print `hw->fw_maj_ver` twice where a minor version may have been intended; this is a local observation only, not proof without checking struct semantics and upstream history.
- `ixgbe_check_illegal_queue()` iterates `IXGBE_MAX_TX_QUEUES` when scanning hardware iCache for E610 MDD fallback; this assumes hardware/register access remains valid for all possible queues, not just currently configured software queues.
- The chunk stops before the public skb xmit functions, so any assessment of Tx preparation must be merged with later queue-selection, skb feature, and `netdev_tx_t` return handling.

## Unresolved Cross-Chunk References

- `static const struct net_device_ops ixgbe_netdev_ops` is only forward-declared in this chunk. Its actual table, including which visible callbacks are exported to the networking stack, appears later.
- `ixgbe_select_queue()`, `ixgbe_xmit_xdp_ring()`, `ixgbe_xmit_frame_ring()`, `__ixgbe_xmit_frame()`, and `ixgbe_xmit_frame()` start after line 9245, so this chunk has Tx descriptor helpers but not the skb entry point that calls them.
- Probe/remove/module registration and PCI error recovery are later in the file; this chunk cannot fully explain allocation of `adapter`, ring arrays, `q_vector`s, MSI-X entries, `ixgbe_wq`, `service_timer`, or the `service_task` work item.
- Interrupt-scheme allocation/teardown helpers such as `ixgbe_init_interrupt_scheme()` and `ixgbe_clear_interrupt_scheme()` are called here but defined outside this range or later in the file.
- Numerous helper calls are defined in sibling ixgbe files, including hardware ops, SR-IOV/VF mailbox operations, DCB programming, Flow Director primitive programming, PTP, IPsec, XSK, FCoE, E610 ACI/link/firmware helpers, and devlink firmware-version refresh.
- The top-level behavior of feature toggles, ethtool, TC flower/u32, bridge/FDB, XDP setup, and netdev features is incomplete because many handlers and operation-table bindings occur after this chunk.
- FCoE-specific continuation is explicitly unresolved: line 9245 opens `#ifdef IXGBE_FCOE`, and the following chunk must cover queue selection and any FCoE transmit behavior before whole-file research can claim complete Tx coverage.
