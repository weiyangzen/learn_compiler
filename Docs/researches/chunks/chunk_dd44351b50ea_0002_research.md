# Chunk Research: chunk_dd44351b50ea_0002

Source path: `sources/linux/drivers/net/ethernet/intel/ixgbe/ixgbe_main.c`
Line range: 9246-12433

## Scope

This chunk is the final large section of `ixgbe_main.c`. It covers transmit entry points, XDP transmit and setup hooks, netdev operations, MAC/MDIO/statistics helpers, DCB and traffic-control setup, cls_u32 Flow Director offload, bridge and macvlan L2 forwarding offload, single-ring quiesce/re-enable helpers, WoL/FW-version helpers, PCI probe/remove, PCI AER recovery, and module registration.

The range begins inside an `IXGBE_FCOE` conditional with `ixgbe_select_queue()` and ends at `module_exit(ixgbe_exit_module)`. It does not include the earlier include/module declarations, many helper definitions used here, or the bodies of most reset/open/close/configuration helpers that this chunk invokes.

## APIs And Entry Points

- `ixgbe_select_queue()` chooses a Tx queue for FCoE/FIP traffic or subordinate macvlan devices. It is wired into `net_device_ops.ndo_select_queue` only under `IXGBE_FCOE`.
- `ixgbe_xmit_xdp_ring()` maps an `xdp_frame` and optional frags into advanced Tx descriptors on an XDP Tx ring and returns `IXGBE_XDP_TX` or `IXGBE_XDP_CONSUMED`.
- `ixgbe_xmit_frame_ring()`, `__ixgbe_xmit_frame()`, and `ixgbe_xmit_frame()` form the normal SKB transmit path used by `ndo_start_xmit`.
- Netdev support APIs in this chunk include `ixgbe_set_mac()`, `ixgbe_ioctl()`, `ixgbe_get_stats64()`, `ixgbe_ndo_get_vf_stats()`, `ixgbe_fix_features()`, `ixgbe_set_features()`, `ixgbe_features_check()`, `ixgbe_ndo_fdb_add()`, bridge get/set link callbacks, XDP BPF callbacks, XDP xmit, and AF_XDP wakeup via the netdev ops table.
- MDIO callbacks `ixgbe_mdio_read()` and `ixgbe_mdio_write()` are assigned to `hw->phy.mdio` during probe and used through MII ioctl infrastructure.
- SAN MAC helpers `ixgbe_add_sanmac_netdev()` and `ixgbe_del_sanmac_netdev()` add/remove the hardware SAN address from `netdev->dev_addrs`.
- DCB and traffic-class APIs include exported `ixgbe_setup_tc()`, `ixgbe_sriov_reinit()` under SR-IOV, `ixgbe_setup_tc_mqprio()`, `__ixgbe_setup_tc()`, and the flow-block callback `ixgbe_setup_tc_block_cb()`.
- cls_u32 offload helpers include hnode add/delete, knode configure/delete, action parsing, jump-table construction, and hardware Flow Director programming through `ixgbe_fdir_*` helpers.
- L2 forwarding offload entry points are `ixgbe_fwd_add()` and `ixgbe_fwd_del()`, wired to `ndo_dfwd_add_station` and `ndo_dfwd_del_station`.
- Ring runtime control APIs `ixgbe_txrx_ring_disable()` and `ixgbe_txrx_ring_enable()` disable or enable one Rx/Tx/XDP queue group while the netdev is running.
- Device lifecycle entry points are `ixgbe_probe()` and `ixgbe_remove()` in the `pci_driver`.
- PCI error-recovery callbacks are `ixgbe_io_error_detected()`, `ixgbe_io_slot_reset()`, and `ixgbe_io_resume()`, collected in `ixgbe_err_handler`.
- Module lifecycle entry points are `ixgbe_init_module()` and `ixgbe_exit_module()`, registered through `module_init()` and `module_exit()`.

## Control Flow

The transmit path starts at `ixgbe_xmit_frame()`, pads small packets to the hardware minimum olinfo payload size, selects either the caller-provided ring or `adapter->tx_ring[skb_get_queue_mapping(skb)]`, rejects disabled rings with `NETDEV_TX_BUSY`, and delegates to `ixgbe_xmit_frame_ring()`. The ring transmit routine precomputes descriptor demand from headlen and frags, may stop the netdev queue if there are not enough descriptors, records the first Tx buffer, handles hardware or software VLAN tags, optionally claims PTP timestamp state, adds SR-IOV context-check flags, applies DCB priority-to-PCP mapping, then selects FCoE, IPsec, TSO, checksum, and ATR processing before calling `ixgbe_tx_map()`. Drop paths free the SKB; timestamp cleanup additionally frees `adapter->ptp_tx_skb`, cancels `ptp_tx_work`, and clears `__IXGBE_PTP_TX_IN_PROGRESS`.

`ixgbe_xmit_xdp_ring()` is a lower-level descriptor builder. It checks descriptor availability for one head descriptor plus XDP frags, stores byte count and frame ownership in the head Tx buffer, DMA-maps the head data and each frag, fills data descriptors, marks only the final descriptor with `IXGBE_TXD_CMD`, orders descriptor visibility with `smp_wmb()`, and advances `ring->next_to_use`. On a mapping failure it walks backward over descriptors already prepared, unmaps DMA mappings, zeroes unmap lengths, and consumes the frame.

Queue selection has two paths. For a subordinate device, `ixgbe_select_queue()` hashes into the subordinate device's traffic-class queue range. For FCoE/FIP with FCoE enabled, it maps either recorded Rx queue or current CPU into the FCoE ring feature indices and offset. Other traffic falls back to `netdev_pick_tx()`.

Statistics collection is lockless. `ixgbe_get_stats64()` enters an RCU read-side section, reads Rx, Tx, and XDP rings with `READ_ONCE()`, and uses `u64_stats_fetch_begin/retry` around per-ring packet and byte counters. Error and multicast counters are copied from `netdev->stats` after the ring totals.

Traffic-class setup is disruptive. `ixgbe_setup_tc()` validates the requested TC count against DCB config and 82598 limitations, closes the running netdev or resets a stopped adapter, clears interrupt resources, updates netdev TC state and DCB flags under `CONFIG_IXGBE_DCB`, validates the hardware priority-to-Rx-buffer mapping, initializes a new interrupt scheme, defragments macvlan pool assignments, and reopens the device if it was running.

cls_u32 offload maps a tc u32 graph onto ixgbe Flow Director state. Hnode callbacks set or clear bits in `adapter->tables`. Knode add/replace checks IPv4 protocol, location bounds, root or jump-table parse model, optional link handles, and action compatibility. Link knodes allocate an `ixgbe_jump_table` plus stored input/mask state and bind a child parse table. Non-link knodes build an `ixgbe_fdir_filter`, parse drop or redirect actions, enforce a single global Flow Director mask across filters, compute the perfect hash, write the perfect filter to hardware, and publish the entry through ethtool FDIR bookkeeping. Delete removes a child-location bit when relevant, tears down child filters and jump-table resources if the deleted knode is a link, or otherwise removes one hardware FDIR entry.

Feature changes normalize software feature flags into adapter reset requirements. `ixgbe_fix_features()` clears LRO when Rx checksum is off, RSC is unsupported, or XDP is active. `ixgbe_set_features()` toggles RSC state, Flow Director perfect/hash capability, RXALL reset requirements, L2 forwarding offload reset, VLAN Rx/filter reprogramming, and calls either `ixgbe_reset_l2fw_offload()`, `ixgbe_do_reset()`, or `ixgbe_set_rx_mode()`.

XDP setup rejects SR-IOV and DCB, rejects rings with RSC or insufficient buffer size, rejects excessive CPU counts relative to XDP queue limits, atomically swaps `adapter->xdp_prog`, and reuses `ixgbe_setup_tc()` when the program-presence state changes. It updates per-ring XDP program pointers for same-mode swaps, drops old BPF refs, wakes AF_XDP queues after enabling XDP, and toggles redirect-target feature state. XDP transmit checks device state and flags, selects a per-CPU XDP ring only when `adapter->xdp_prog` is active, optionally takes `ring->tx_lock` behind the `ixgbe_xdp_locking_key` static branch, transmits frames until one fails, and flushes the tail when requested.

Probe is a long staged initialization pipeline. It rejects unexpected VF devices, enables PCI memory decoding, sets DMA masks, requests BARs, saves PCI state, allocates devlink and netdev storage, maps BAR0, installs hardware operation tables, initializes EEPROM/PHY/MDIO/netdev ops/ethtool ops, calls `ixgbe_sw_init()`, handles E610 firmware recovery mode, reads E610 capabilities and flash data, configures feature bits, resets hardware, enables SR-IOV where configured, validates EEPROM and MAC address, initializes service work/timer and interrupt scheme, initializes ring stats sync state, determines WoL and firmware version, checks PCIe bandwidth, starts hardware, registers devlink port and netdev, initializes optional DCA/SR-IOV/HWMON/debug/MDIO/devlink regions/firmware logging, and has ordered error labels that undo resources from the point of failure.

Remove is the inverse lifecycle path. It unregisters devlink and regions, deinitializes firmware logging and debug state, marks removal, cancels service work, disables E610 link-status events, unregisters MDIO, tears down DCA/HWMON/SAN MAC/SR-IOV/netdev/devlink port/IPsec/interrupts/hardware control, frees DCB IEEE state, iounmaps BARs, releases PCI memory regions, frees Flow Director jump tables and adapter-owned allocations, disables the PCI device if this path owns that transition, frees netdev and devlink, and destroys the E610 ACI mutex.

PCI AER recovery first has an SR-IOV special case. When a VF appears to have caused the PCIe error, it walks up to the root port, reads AER header log dwords, extracts the requestor ID, maps MAC type to VF device ID, finds the offending VF PCI device, issues FLR if present, increments `vferr_refcount`, and returns recovered. Otherwise it detaches the netdev, closes it for suspend when running, disables the PCI device unless permanent failure, and requests slot reset. Slot reset reenables memory, restores saved state, clears `__IXGBE_DISABLED`, wakes from D3, resets hardware, clears WUS, and reports recovered. Resume reopens and reattaches the netdev unless draining a VF error reference count.

Module init creates the global single-threaded workqueue, initializes debug support, registers the PCI driver, and optionally registers DCA notification. Exit unregisters DCA, unregisters the PCI driver, exits debug support, and destroys the workqueue.

## State And Data Effects

- Tx rings: `next_to_use`, descriptor contents, `tx_buffer_info[]`, `next_to_watch`, `tx_stats.tx_busy`, `__IXGBE_TX_DISABLED`, and ring stats are modified in normal SKB, XDP, and ring-disable paths.
- DMA state: XDP transmit creates `DMA_TO_DEVICE` mappings for frame data and frags and records them in Tx buffers for later cleanup; mapping-failure cleanup must match the descriptor walk.
- SKB ownership: successful normal Tx passes ownership to the ring via `first->skb`; drop paths free the SKB and clear the pointer. PTP timestamping takes an extra skb ref in `adapter->ptp_tx_skb`.
- Adapter flags and feature state: DCB, VMDQ, SR-IOV, Flow Director hash/perfect capability, RSC enabled/capable, auto-disable-VF, FCoE capability/enabled, DCA enabled, WoL, and XDP program state are read or written.
- Netdev state: features, hw features, VLAN/MPLS/encapsulation features, xdp features, min/max MTU, priv flags, ops, dcbnl ops, UDP tunnel info, carrier state, name, devlink port binding, subordinate-channel bindings, TC mappings, and bridge mode are configured.
- Hardware registers: this chunk writes Tx/Rx descriptor control registers, interrupt mask/enable registers, bridge/VMDq registers, WUS, PFDTXGSWC, VMD_CTL, DCA control, and many registers indirectly through `hw->mac.ops`, `hw->eeprom.ops`, FDIR helpers, reset/start/link helpers, and ring configuration helpers.
- Flow Director state: `adapter->tables`, `adapter->jump_tables[]`, `child_loc_map`, stored jump input/mask, `adapter->fdir_mask`, `fdir_filter_list`, and hardware perfect filters are maintained under `fdir_perfect_lock` for hardware updates.
- Macvlan/L2 forwarding state: `adapter->fwd_bitmask`, `num_rx_pools`, VMDQ feature limits, subordinate channel IDs, `ixgbe_fwd_adapter` allocations, ring `netdev` pointers, and pool-to-queue mappings are assigned and released.
- XDP state: `adapter->xdp_prog`, per-ring `xdp_prog`, XDP queue count, XSK pool wakeups, redirect-target capability, static-branch-controlled locking, and XDP ring tail writes are managed.
- PCI/device lifecycle state: PCI enable/disable, BAR mapping, driver data, devlink registration, netdev registration, service timer/work, interrupt scheme, DCA requester, SR-IOV VFs, MDIO bus, HWMON sysfs, firmware logging, and E610 ACI lock ownership are established and torn down.
- Error recovery state: `__IXGBE_SERVICE_INITED`, `__IXGBE_DISABLED`, `__IXGBE_REMOVING`, netif device attached/detached state, and `vferr_refcount` determine recovery behavior.

## Dependencies

- Core Linux networking APIs: `struct net_device_ops`, SKB helpers, VLAN helpers, traffic-control setup, flow block callbacks, cls_u32 offload structs, tc actions, macvlan offload APIs, bridge netlink helpers, XDP/BPF netdev APIs, AF_XDP wakeup, NAPI, RCU, RTNL, and u64 stats synchronization.
- PCI and device APIs: PCI probe/remove/error handlers, PCI resource management, DMA mask setup, BAR mapping, AER capability reads, FLR, device wakeup, devlink registration, and PM ops.
- ixgbe helpers defined outside this chunk: reset/open/close/down/up paths, interrupt scheme allocation, ring configuration and cleanup, Rx/Tx resource setup, Flow Director helpers, ATR/TSO/checksum/FCoE/IPsec transmit helpers, MAC/VLAN/filter programming, SR-IOV management, DCB config, PTP hwtstamp, XSK setup/wakeup, devlink/fwlog/debug/HWMON support, E610 flash/caps/ACI support, and hardware register access helpers.
- Hardware operation tables installed from `ixgbe_info_tbl[ent->driver_data]`: MAC, link, EEPROM, PHY, and mailbox operations are copied during probe and used throughout this chunk.
- Compile-time feature gates materially change the API surface: `IXGBE_FCOE`, `CONFIG_PCI_IOV`, `CONFIG_IXGBE_IPSEC`, `CONFIG_IXGBE_DCB`, `CONFIG_NET_CLS_ACT`, `CONFIG_IXGBE_DCA`, `CONFIG_IXGBE_HWMON`, and `CONFIG_DCB`.
- Data structures from ixgbe headers include `struct ixgbe_adapter`, `struct ixgbe_ring`, `struct ixgbe_tx_buffer`, `struct ixgbe_fdir_filter`, `union ixgbe_atr_input`, `struct ixgbe_jump_table`, `struct ixgbe_fwd_adapter`, `struct ixgbe_hw`, ring feature indexes, state bits, flags, and register/descriptor macros.
- External parser model data such as `ixgbe_ipv4_jumps` and match field tables from `ixgbe_model.h` are required for cls_u32 offload to interpret tc keys and link handles.

## Risks And Invariants

- Descriptor accounting is a hard invariant. `ixgbe_xmit_frame_ring()` must reserve enough descriptors for all SKB fragments plus context/gap descriptors, and `ixgbe_xmit_xdp_ring()` must not overrun ring space when XDP frags are present.
- Tx descriptor ordering depends on `smp_wmb()` before publishing `next_to_watch` and on `wmb()` before ringing XDP tail. Weakening these barriers can race cleanup or hardware fetch.
- Timestamp state is single-flight. If the Tx path claims `__IXGBE_PTP_TX_IN_PROGRESS` and later drops or fails mapping, it must cancel work, release `ptp_tx_skb`, and clear the bit or future timestamps can stall.
- `ixgbe_setup_tc()` is disruptive and reentrant-sensitive: it closes/resets the device, clears and rebuilds interrupts, and may reopen. Callers such as XDP setup, SR-IOV reinit, macvlan pool changes, and mqprio must tolerate this reset boundary.
- DCB, XDP, SR-IOV, RSC/LRO, ATR, perfect Flow Director, and L2 forwarding offload have explicit mutual exclusions. Missing one exclusion can create incompatible queue layouts or unsupported hardware modes.
- cls_u32 offload assumes IPv4 and chain 0 only, rejects hash tables with divisors, and requires all installed perfect filters to share one mask. Userspace-visible tc configuration can fail if it violates those hardware constraints.
- cls_u32 location handling uses `loc - 1` for child location maps while root hardware programming uses `loc`; invalid zero or out-of-range handles would be risky if not rejected by tc/core assumptions or earlier checks.
- Flow Director updates must remain protected by `adapter->fdir_perfect_lock` around hardware and software list changes; partial failure after hardware writes or mask changes would desynchronize ethtool and hardware state.
- Macvlan forwarding offload relies on destination-MAC filtering capability and single-queue subordinate devices. It also mutates `IXGBE_FLAG_SRIOV_ENABLED` to enter VMDQ mode even for L2 forwarding, so feature interactions with real SR-IOV need care.
- `ixgbe_fwd_add()` allocates `accel` before optionally calling `ixgbe_fwd_ring_up()`, but on a `ixgbe_fwd_ring_up()` error the visible code returns `ERR_PTR(err)` without freeing `accel` or clearing the pool bit. Cross-check with callers or surrounding kernel version is needed before changing this path.
- Probe error labels depend on precise initialization order. Moving allocations or side effects across labels can leak resources, double-free state, or dereference `adapter` before it exists.
- Devlink lock lifetime spans port registration and netdev registration in probe. Error paths must unlock exactly once and unregister only objects that were registered.
- PCI AER VF detection reads root-port AER logs and infers VF identity from requestor ID bits. This is hardware-family-specific and intentionally bypasses full PF reset for recoverable VF errors.
- `ixgbe_remove()` must cancel service work before tearing down resources it may touch, and must unregister netdev before freeing rings and adapter allocations.
- `ixgbe_validate_rtr()` modifies `IXGBE_RTRUP2TC` based on extracted priority mappings; the local bit clearing expression is subtle and should be compared against the register layout before any maintenance changes.

## Unresolved Cross-Chunk References

- The opening `#ifdef IXGBE_FCOE` for `ixgbe_select_queue()` is before line 9246; this chunk starts at the function body and only shows the closing `#endif`.
- Normal Tx offload helpers `ixgbe_tso()`, `ixgbe_tx_csum()`, `ixgbe_tx_map()`, `ixgbe_atr()`, FCoE FSO helpers, IPsec Tx helpers, and descriptor stop logic are defined before this chunk.
- Ring allocation, cleanup, interrupt scheme management, reset, open, close, suspend, shutdown, watchdog, service task, and stats update implementations are earlier in `ixgbe_main.c`.
- SR-IOV ndo callbacks referenced in `ixgbe_netdev_ops` are outside this chunk, including VF MAC/VLAN/rate/spoof/link/RSS/trust/config handlers and `ixgbe_pci_sriov_configure()`.
- XSK helpers `ixgbe_xsk_pool_setup()` and `ixgbe_xsk_wakeup()` are declared or implemented outside this visible range.
- PTP hwtstamp callbacks and PTP Tx work behavior are outside this chunk, though this transmit path manipulates their state.
- Devlink, firmware logging, debug, HWMON, DCA, E610 flash/caps/recovery helpers, and hardware operation tables are external dependencies not defined here.
- `ixgbe_model.h` parse tables and match-field callbacks determine which cls_u32 keys are accepted; this chunk only consumes those tables.
- Module globals such as `ixgbe_driver_name`, `ixgbe_driver_string`, `ixgbe_pci_tbl`, `ixgbe_info_tbl`, `max_vfs`, `allow_unsupported_sfp`, `debug`, `ixgbe_wq`, and the DCA notifier are declared before this chunk.
