# Chunk Research: chunk_33f558e91fc6_0001

Source path: `sources/linux/drivers/net/ethernet/intel/igb/igb_main.c`  
Line range: 1-9557

## Scope And Role

This chunk covers the first 9,557 lines of Intel's `igb` PCI Ethernet driver main implementation. It contains module registration, the PCI ID table, most of the probe/remove path, interrupt and queue-vector setup, netdev operations, Tx/Rx descriptor setup, the primary SKB and XDP datapaths, NAPI polling, watchdog/reset handling, SR-IOV mailbox handling, VLAN/MAC filtering, statistics, PTP interrupt dispatch, MII/ioctl helpers, and the beginning of shutdown/WoL handling.

The chunk is not a complete file view. It ends inside `igb_deliver_wake_packet()` after `__igb_shutdown()` and before the PM resume/runtime-PM, PCI error-recovery, RAR programming, VF admin wrappers, DMAC, I2C byte access, queue reinit, and NFC filter restore/exit definitions.

## APIs And Visible Functions

Primary kernel entry points and callback tables in this chunk:

- `igb_init_module()` / `igb_exit_module()` register and unregister the `pci_driver`, with optional DCA notifier registration.
- `igb_probe()` initializes a PF `net_device` from a PCI device: enables PCI memory access and DMA, maps BAR0, copies hardware ops from `e1000_info`, initializes software state, validates NVM and MAC address, configures netdev features, sets up WoL capability, resets hardware, initializes I2C/PTP/DCA/HWMON/MAS where available, registers the netdev, and logs hardware identity.
- `igb_remove()` reverses probe state: runtime-PM get, HWMON/I2C/PTP teardown, timers/work cancellation, DCA/SR-IOV disable, netdev unregister, interrupt scheme cleanup, BAR/resource release, table frees, and PCI disable.
- `igb_netdev_ops` wires Linux networking callbacks to local handlers: open/stop, start_xmit, stats, multicast/unicast mode, MAC address, MTU, MII ioctl, Tx timeout, VLAN add/kill, SR-IOV VF controls, feature changes, FDB add, feature check, TC setup, BPF/XDP setup and xmit, AF_XDP wakeup, and hardware timestamp get/set.
- `__igb_shutdown()` handles suspend/shutdown setup through line 9552: detaches netdev, closes if running, suspends PTP, clears interrupts, configures wake filters or powers down/up link, releases firmware control, and disables the PCI device.

Important non-static functions defined in this chunk and likely used by sibling files:

- Hardware/context helpers: `igb_get_hw_dev()`, `igb_rd32()`, `igb_read_pci_cfg()`, `igb_write_pci_cfg()`, `igb_read_pcie_cap_reg()`, `igb_write_pcie_cap_reg()`, `igb_set_spd_dplx()`.
- Runtime lifecycle: `igb_open()`, `igb_close()`, `igb_up()`, `igb_down()`, `igb_reinit_locked()`, `igb_reset()`, `igb_power_up_link()`.
- Queue/ring setup and cleanup: `igb_set_queue_napi()`, `igb_setup_tx_resources()`, `igb_setup_rx_resources()`, `igb_setup_tctl()`, `igb_configure_tx_ring()`, `igb_setup_rctl()`, `igb_setup_srrctl()`, `igb_free_tx_resources()`, `igb_clean_tx_ring()`, `igb_free_rx_resources()`, `igb_clean_rx_ring()`, `igb_alloc_rx_buffers()`.
- Datapath helpers: `igb_xmit_xdp_ring()`, `igb_xmit_frame_ring()`, `igb_xdp_xmit_back()`, `igb_process_skb_fields()`, `igb_finalize_xdp()`, `igb_update_rx_stats()`.
- Stats/filter helpers: `igb_update_stats()`, `igb_add_mac_steering_filter()`, `igb_del_mac_steering_filter()`.

Major static helper groups:

- Register/debug dumping: `igb_regdump()`, `igb_dump()`.
- I2C bit-bang accessors and adapter setup: `igb_get_i2c_data()`, `igb_set_i2c_data()`, `igb_set_i2c_clk()`, `igb_get_i2c_clk()`, `igb_init_i2c()`, `igb_remove_i2c()`, optional `igb_set_i2c_bb()`.
- Interrupt scheme: `igb_cache_ring_register()`, `igb_write_ivar()`, `igb_assign_vector()`, `igb_configure_msix()`, `igb_request_msix()`, `igb_set_interrupt_capability()`, `igb_alloc_q_vector()`, `igb_alloc_q_vectors()`, `igb_init_interrupt_scheme()`, `igb_request_irq()`, `igb_free_irq()`, `igb_irq_disable()`, `igb_irq_enable()`.
- Traffic-class offload: `igb_config_tx_modes()`, `igb_save_txtime_params()`, `igb_save_cbs_params()`, `igb_setup_tx_mode()`, `igb_offload_cbs()`, `igb_parse_cls_flower()`, `igb_configure_clsflower()`, `igb_delete_clsflower()`, `igb_setup_tc()`, `igb_offload_txtime()`.
- Tx path: `igb_tx_ctxtdesc()`, `igb_tso()`, `igb_tx_csum()`, `igb_tx_cmd_type()`, `igb_tx_olinfo_status()`, `igb_maybe_stop_tx()`, `igb_tx_map()`, `igb_xmit_frame()`, `igb_tx_timeout()`, `igb_reset_task()`.
- Rx path and NAPI: `igb_poll()`, `igb_clean_tx_irq()`, `igb_reuse_rx_page()`, `igb_can_reuse_rx_page()`, `igb_add_rx_frag()`, `igb_construct_skb()`, `igb_build_skb()`, `igb_run_xdp()`, `igb_rx_checksum()`, `igb_rx_hash()`, `igb_is_non_eop()`, `igb_cleanup_headers()`, `igb_get_rx_buffer()`, `igb_put_rx_buffer()`, `igb_clean_rx_irq()`, `igb_alloc_mapped_page()`.
- SR-IOV and VF mailbox support: `igb_probe_vfs()`, `igb_enable_sriov()`, `igb_disable_sriov()`, `igb_sriov_reinit()`, `igb_vf_configure()`, `igb_ping_all_vfs()`, `igb_set_vf_promisc()`, `igb_set_vf_multicasts()`, `igb_restore_vf_multicasts()`, VF VLAN helpers, `igb_vf_reset*()`, `igb_msg_task()`.
- VLAN/MAC filtering: `igb_set_mac()`, `igb_write_mc_addr_list()`, VLAN promiscuous helpers, `igb_set_rx_mode()`, MAC table add/delete helpers, PF/VF VLAN programming.
- Link/watchdog/PTP interrupt handling: `igb_has_link()`, `igb_watchdog()`, `igb_watchdog_task()`, `igb_update_phy_info()`, `igb_tsync_interrupt()`, `igb_msix_other()`, `igb_msix_ring()`, `igb_intr_msi()`, `igb_intr()`.

## Control Flow

Module load goes through `igb_init_module()`, optionally registers a DCA notifier, and registers `igb_driver`. The actual `struct pci_driver` definition is outside this chunk, but `igb_probe()` and `igb_remove()` are fully visible and form the main device lifecycle.

`igb_probe()` is the dominant initialization flow. It rejects unexpected VF PCI devices, enables PCI memory access, sets 64-bit coherent DMA, requests memory BARs, allocates a multiqueue Ethernet device, maps MMIO, installs `igb_netdev_ops` and ethtool ops, copies MAC/PHY/NVM operation tables, reads hardware invariants, calls `igb_sw_init()`, configures feature flags, validates NVM and MAC address, derives WoL policy from NVM/device/vendor special cases, resets hardware, initializes optional buses/features, registers the netdev, initializes PTP, and returns with runtime PM idled. The error path unwinds in reverse order through labeled exits and also disables SR-IOV and interrupt scheme state when necessary.

`igb_sw_init()` seeds ring counts, interrupt moderation, frame sizes, locks, VF count from module parameter, MAC/VLAN shadow tables, queue configuration, interrupt vectors, and marks the adapter down. `igb_probe_vfs()` may allocate VFs before final queue sizing; `igb_init_queue_configuration()` chooses RSS queue count and whether Tx/Rx queues are paired based on MAC type, VF allocation, and online CPU count.

Open/close has two related paths. `__igb_open()` handles normal open and resume open: it refuses test mode, obtains runtime PM if needed, allocates all Tx/Rx descriptor rings, powers up link, configures hardware before IRQ registration, requests IRQs, publishes real queue counts, enables NAPI, enables interrupts, notifies VFs of PF reset completion, starts Tx queues, and schedules the watchdog. `igb_up()` is the shorter post-reset reopen path after resources and IRQs already exist. `__igb_close()` calls `igb_down()`, frees IRQs, and frees descriptor resources. `igb_down()` marks down state, disables Rx/Tx in hardware, exits NFC filters, stops carrier/queues, disables IRQs, disables NAPI, deletes timers, snapshots stats, resets hardware if PCI is online, clears VLAN promisc state, cleans rings, and reapplies DCA tags after reset.

Interrupt setup prefers MSI-X. `igb_set_interrupt_capability()` sizes queue/vector counts, tries `pci_enable_msix_range()`, falls back to MSI/legacy, and disables SR-IOV if MSI-X is unavailable. `igb_request_irq()` requests the "other" MSI-X vector plus per-ring vectors; on MSI-X request failure it frees resources, rebuilds the interrupt scheme without MSI-X, reconfigures hardware, then tries MSI and finally legacy shared IRQ. Ring interrupts schedule NAPI; "other", MSI, and legacy interrupt handlers also process link status, reset causes, DMA out-of-sync, VF mailbox events, and PTP time-sync causes.

The Tx SKB flow is `igb_xmit_frame()` -> `igb_xmit_frame_ring()`. It pads too-small frames, maps the skb to a queue, reserves descriptors, records first-buffer metadata, handles PTP Tx timestamp ownership, records VLAN flags, emits TSO or checksum context descriptors, maps SKB head and frags to advanced Tx descriptors in `igb_tx_map()`, updates BQL, applies memory barriers, records `next_to_watch`, and rings the tail when needed. Completion is in `igb_clean_tx_irq()`, which walks descriptors through `next_to_watch`, consumes SKBs or XDP frames, unmaps DMA, updates per-ring and q-vector stats, completes AF_XDP Tx frames, may push zerocopy Tx, detects hung Tx units, and wakes stopped subqueues when enough descriptors are free.

The XDP transmit path shares Tx rings. `igb_xdp_setup()` validates Rx buffer sizes, swaps adapter and ring BPF program pointers, closes/reopens the device when enabling/disabling XDP changes queue memory model, and toggles redirect target features. `igb_xdp_xmit()` and `igb_xdp_xmit_back()` lock the selected Tx queue, update Tx timeout accounting, and call `igb_xmit_xdp_ring()`, which maps an `xdp_frame` and frags to descriptors and rings the tail.

The Rx path is driven from `igb_poll()`. It optionally updates DCA tags, cleans Tx, then chooses normal Rx or AF_XDP zerocopy Rx based on `ring->xsk_pool`. Normal `igb_clean_rx_irq()` replenishes buffers in batches, reads completed descriptors, synchronizes DMA, extracts inline PTP packet timestamps, runs XDP before SKB construction, handles XDP_TX/REDIRECT/DROP/PASS outcomes, builds or constructs SKBs from page-backed buffers, manages page reuse/refcount bias, handles multi-descriptor packets, drops frames with hardware errors unless RXALL is enabled, fills checksum/hash/VLAN/timestamp/protocol fields, submits packets through GRO, flushes XDP redirects/Tx tails, updates stats, and refills descriptors.

The watchdog path handles link and maintenance outside interrupt context. Link status interrupts set `hw->mac.get_link_status` and schedule the watchdog timer. `igb_watchdog_task()` checks link, handles Media Autosense swaps and media-change resets, updates carrier, reads speed/duplex/flow-control, adjusts timeout factor, checks downshift/thermal events, pings VFs, applies VF rate limits, schedules PHY info refresh, updates stats, detects queued Tx work after link loss, schedules Rx allocation retry interrupts, checks spoof events, and calls PTP hang detectors.

SR-IOV control is split between setup and mailbox runtime. `igb_enable_sriov()` allocates VF state and optional extra VF MAC filter list, configures each VF, disables DMA coalescing, optionally reinitializes queues, and calls `pci_enable_sriov()` if needed. `igb_disable_sriov()` refuses to deallocate assigned VFs, disables PCI SR-IOV, frees VF state under `vfs_lock`, restores queue reuse and DMAC state, and optionally reinitializes. Runtime mailbox handling in `igb_msg_task()` serializes over VFs and dispatches reset, MAC, promiscuous, multicast, LPE, and VLAN requests with ACK/NACK replies.

VLAN and MAC filter control uses both software shadow state and hardware tables. `igb_set_rx_mode()` computes promiscuous/allmulti/unicast modes, syncs multicast and unicast filters, enables or disables VLAN filter/promisc behavior, writes RCTL/RLPML/VMOLR, updates UTA for VMDq, and restores VF multicast settings. `active_vlans`, `shadow_vfta`, VFTA, VLVF pool bits, PF pool id, and VF assigned VLANs are coordinated by `igb_vlan_rx_add_vid()`, `igb_vlan_rx_kill_vid()`, `igb_restore_vlan()`, and VF VLAN helpers.

Traffic-control offload supports i210 CBS and ETF launchtime plus flower classification. CBS/launchtime settings are saved in per-Tx-ring state and applied by `igb_config_tx_modes()` through i210 Qav registers, queue mode/priority, Tx/Rx packet-buffer repartitioning, idleslope and hiCredit programming, and TQAVCTRL toggles. Flower offload accepts only basic/control/Ethernet/VLAN keys with full masks, translates classid to hardware traffic class, checks duplicates against ethtool and cls_flower NFC lists under `nfc_lock`, and installs/removes hardware filters through ethtool helpers.

## State And Data Mutation

The central mutable object is `struct igb_adapter`, reached from `netdev_priv(netdev)` or `hw->back`. This chunk initializes and mutates:

- Hardware identity and ops: `adapter->hw`, `adapter->ei`, MAC/PHY/NVM ops, MMIO pointers, PCI config access, bus info, firmware version, management pass-through, MAS capability, EEE policy, and PTP state.
- Runtime flags and bits: `adapter->flags`, `adapter->state` bits such as `__IGB_DOWN`, `__IGB_RESETTING`, `__IGB_TESTING`, and `__IGB_PTP_TX_IN_PROGRESS`, plus feature-specific flags for MSI-X/MSI, queue pairing, VLAN promisc, DCA, DMAC, FQTSS, EEE, MAS, WoL, and media reset.
- Queue topology: `rss_queues`, `num_rx_queues`, `num_tx_queues`, `num_q_vectors`, `q_vector[]`, `rx_ring[]`, `tx_ring[]`, MSI-X entries, `eims_enable_mask`, `eims_other`, ring register indices, and NAPI-to-netdev queue bindings.
- Ring state: descriptor counts, DMA descriptor memory, software buffer arrays, `next_to_use`, `next_to_clean`, `next_to_alloc`, tail register addresses, XDP program pointers, AF_XDP pool pointers, queue index, ring flags, per-ring CBS/launchtime parameters, and per-ring u64 stats syncp objects.
- Packet accounting: `adapter->stats`, `adapter->stats64`, `tx_timeout_count`, `tx_hwtstamp_skipped`, q-vector byte/packet totals for interrupt moderation, and hardware counter accumulation from many E1000 registers.
- Filter state: `mac_table`, default MAC entry, `active_vlans`, `shadow_vfta`, `mng_vlan_id`, NFC filter lists and count, cls_flower list, and multicast/unicast hardware tables.
- VF state: `vfs_allocated_count`, `vf_data`, `vf_mac_list`, `vf_macs`, per-VF flags, administratively set MAC/VLAN/QoS, spoof/trust bits, multicast hash lists, CTS/last_nack state, and VF Tx-rate state whose updater is outside this chunk.
- Link and timer/work state: watchdog and PHY-info timers, reset/watchdog work, carrier state, `link_speed`, `link_duplex`, `tx_timeout_factor`, `link_check_timeout`, and `copper_tries`.
- PTP-related state visible here: `ptp_flags`, `ptp_clock`, `ptp_caps`, `tmreg_lock`, `timecounter`, periodic-output configuration, external timestamp dispatch, Tx timestamp in-progress state, `ptp_tx_skb`, and `ptp_tx_start`.

Concurrency is managed through RTNL around reinit/remove/shutdown paths, spinlocks for stats/NFC/VF state, NAPI serialization for datapath cleanup, netdev Tx queue locks for XDP/AF_XDP shared Tx rings, RCU-delayed freeing of q_vectors because stats may read rings concurrently, state bits for down/reset/PTP ownership, and memory barriers around descriptor ownership transitions.

## Dependencies

Direct local include:

- `igb.h`, which brings adapter/ring structures, hardware constants, helper prototypes, and inline ring/XDP helpers.

Important sibling-file dependencies:

- `e1000_82575.c`, `e1000_i210.c`, `e1000_mac.c`, `e1000_phy.c`, `e1000_nvm.c`, and `e1000_mbx.c` provide MAC/PHY/NVM/MBX operation tables and register helpers used through `hw->*.ops` or direct `igb_*` calls.
- `igb_ethtool.c` provides `igb_set_ethtool_ops()`, NFC filter add/erase, and RSS indirection table writes.
- `igb_ptp.c` provides PTP initialization, reset/suspend/stop, timestamp config callbacks, Tx/Rx timestamp extraction, and hang detection used by this chunk.
- `igb_xsk.c` provides AF_XDP pool setup, zerocopy Rx/Tx cleanup, XSK wakeup, and pool lookup helpers used by ring setup and NAPI.
- `igb_hwmon.c` provides optional sysfs thermal sensor integration under `CONFIG_IGB_HWMON`.

Kernel subsystem dependencies include PCI, netdevice, NAPI, BQL, DMA mapping, page-frag recycling, XDP/BPF/AF_XDP, TC flower/CBS/ETF offload, VLAN/FDB APIs, runtime PM, PTP clock APIs, MII ioctls, I2C bit-banging, DCA, SR-IOV, timers/workqueues, rtnl locking, spinlocks, RCU, and MMIO register access.

Hardware dependencies are pervasive: E1000 register offsets/bit definitions, per-MAC behavior for 82575/82576/82580/i350/i354/i210/i211, VMDq/VF pool register layout, RAR/VFTA/VLVF/VMOLR semantics, MSI-X IVAR/MSIXBM differences, i210 Qav/TQAV registers, timestamp registers, and WoL wake-filter registers.

## Risks And Maintenance Notes

Interrupt fallback changes queue topology and SR-IOV availability. If MSI-X cannot be used, this chunk disables VF state and collapses to one Tx/Rx queue. Changes to vector allocation, queue pairing, or SR-IOV setup can silently alter visible queue counts, VF operation, RSS, and AF_XDP/XDP queue assumptions.

Descriptor ownership is barrier-sensitive. The Tx and Rx paths rely on `dma_wmb()`, `dma_rmb()`, `smp_rmb()`, and `smp_wmb()` around descriptor writes, `next_to_watch`, and hardware tail updates. Moving these barriers or changing descriptor fields can create rare DMA races.

The Tx cleanup path handles SKB, XDP, and XSK buffer types in one ring. Any new Tx buffer type or error path must update DMA unmap, object free, BQL, XSK completion, and timestamp cleanup consistently.

Page reuse in Rx uses page reference biasing and different offset rules for small versus large page sizes. Bugs here can become memory corruption, use-after-free, DMA reuse of CPU-owned pages, or leaks under XDP and GRO load.

XDP program transitions close/reopen the device when memory model changes, but direct program replacement updates ring pointers without full reset. Races with NAPI and AF_XDP pool changes must respect `READ_ONCE`/`WRITE_ONCE`, netdev running state, and queue locks.

PTP Tx timestamping allows only one in-flight timestamp skb. Drop/error paths must clear `__IGB_PTP_TX_IN_PROGRESS`, release `ptp_tx_skb`, and cancel 82576 work as this chunk does in `igb_xmit_frame_ring()`.

VLAN promisc and SR-IOV pool filtering are intertwined. PF pool id is derived from `vfs_allocated_count`, VLVF entries may contain PF and VF pool bits, and VLAN promisc mode rewrites all VFTA bits. Incorrect cleanup can either leak VLAN access to VFs or make the PF miss VLAN traffic.

`igb_update_mng_vlan()` appears to remove `vid` rather than `old_vid` in the stale-management-VLAN cleanup branch. This may be intentional due to surrounding hardware semantics, but it is a visible maintenance risk worth checking before modifying that code.

`igb_save_txtime_params()` and `igb_save_cbs_params()` reject `queue > adapter->num_tx_queues`, which allows `queue == adapter->num_tx_queues` through to `adapter->tx_ring[queue]`. Callers in this chunk restrict i210 CBS/ETF queues to 0..1 first, but the helper boundary itself is fragile if reused.

`igb_delete_clsflower()` declares `struct igb_nfc_filter *filter;` and then uses it after an `hlist_for_each_entry()` search. The loop macro behavior usually leaves the cursor usable for the found element, but "not found" handling depends on macro expansion and should be treated carefully if refactored.

Several hardware operations are best-effort or logged but not fatal after initialization, such as EEE setup, thermal sensor sysfs setup, VF MAC filter list allocation, DCA requester addition, and some PHY reads in watchdog. This is deliberate availability behavior, not simple error propagation.

Shutdown/WoL is only partly visible. This chunk configures wake filters and link power state, but the actual wake packet delivery and resume/recovery paths are outside the range, so lifecycle correctness cannot be fully judged from this chunk alone.

## Unresolved Cross-Chunk References

`igb_deliver_wake_packet()` starts at line 9554 and is incomplete at the chunk boundary. The rest of wake packet extraction and delivery is in the next chunk.

Power-management continuation is outside this range: `igb_suspend()`, `__igb_resume()`, `igb_resume()`, runtime idle/suspend/resume, and `igb_shutdown()` are defined after line 9557 and complete the lifecycle started by `__igb_shutdown()`.

The final `struct pci_driver igb_driver` definition is after this chunk. It resolves the exact `.probe`, `.remove`, `.shutdown`, `.sriov_configure`, PM ops, and PCI error-handler wiring.

PCI error recovery callbacks declared near the top, `igb_io_error_detected()`, `igb_io_slot_reset()`, and `igb_io_resume()`, are defined after the chunk. They are needed to complete reset/down/up behavior under AER/slot reset.

`igb_rar_set_index()` is declared and heavily used here for MAC table programming, but its definition is after line 9557. The exact RAL/RAH register sync behavior, VF pool selection, source-address filtering, and queue steering encoding are unresolved in this chunk.

`igb_set_vf_mac()`, `igb_ndo_set_vf_mac()`, `igb_ndo_set_vf_bw()`, `igb_ndo_set_vf_spoofchk()`, `igb_ndo_set_vf_trust()`, `igb_ndo_get_vf_config()`, `igb_check_vf_rate_limit()`, and low-level VF rate programming are declared or referenced here but defined after the boundary.

`igb_vmm_control()` is declared and called from `igb_setup_mrqc()` but defined later, so the exact virtualization-mode register programming is unresolved.

`igb_init_dmac()` is declared and called from `igb_reset()` but defined after this chunk. DMA coalescing setup and its interaction with SR-IOV/packet-buffer allocation require the later definition.

`igb_nfc_filter_exit()` and `igb_nfc_filter_restore()` are called by down/configure paths but defined after this chunk. Full ntuple/filter persistence across reset depends on those definitions plus `igb_ethtool.c`.

I2C byte-level helpers `igb_read_i2c_byte()` and `igb_write_i2c_byte()` are outside this chunk, although bit-bang bus setup and GPIO accessors are visible here.

`igb_reinit_queues()` is outside this chunk. It likely composes interrupt-scheme teardown/rebuild with close/open behavior and is needed for ethtool queue-count changes.

AF_XDP zerocopy functions such as `igb_clean_rx_irq_zc()`, `igb_alloc_rx_buffers_zc()`, `igb_xmit_zc()`, `igb_clean_rx_ring_zc()`, `igb_xsk_pool()`, and `igb_xsk_pool_setup()` are external to this file or outside the visible code; this chunk shows their integration points but not their internal buffer ownership rules.

PTP functions in `igb_ptp.c` are external to the chunk. This chunk dispatches interrupts and calls timestamp helpers, but clock registration, timestamp mode programming, overflow work, and hang cleanup are resolved in the PTP file.
