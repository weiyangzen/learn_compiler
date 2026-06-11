## `sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_main.c`

**Purpose:** Main Linux kernel driver implementation for Intel i40e XL710/X710-class Ethernet devices. This chunk covers module registration data, PCI IDs, memory/resource helpers, VSI/PF statistics, MAC/VLAN filter synchronization, RSS and traffic-class queue mapping, Tx/Rx ring setup, interrupt setup/handling, VSI open/close/up/down paths, DCB/mqprio/channel handling, macvlan forwarding channels, and tc-flower cloud-filter offload plumbing. The chunk ends inside `i40e_do_reset()`.

**Important symbols/configuration:**
- Module identity: `i40e_driver_name`, `i40e_driver_string`, `MODULE_DESCRIPTION`, `MODULE_IMPORT_NS("LIBIE")`, `MODULE_IMPORT_NS("LIBIE_ADMINQ")`, `MODULE_LICENSE`.
- PCI binding: `i40e_pci_tbl` lists supported Intel device IDs, including XL710/X722/X710/N3000/25G variants; exported via `MODULE_DEVICE_TABLE`.
- Global driver state: `debug` module parameter, `i40e_wq` service workqueue.
- Memory helpers: `i40e_allocate_dma_mem`, `i40e_free_dma_mem`, `i40e_allocate_virt_mem`, `i40e_free_virt_mem`.
- Resource tracking: `i40e_get_lump` / `i40e_put_lump` allocate contiguous queue/vector resources; special-cases FDIR VSI queue placement.
- Service/reset scheduling: `i40e_service_event_schedule`, `i40e_tx_timeout`, beginning of `i40e_do_reset`.
- Statistics: `i40e_update_eth_stats`, `i40e_update_pf_stats`, `i40e_update_vsi_stats`, `i40e_update_veb_stats`, reset helpers for PF/VSI stats, 32/48/64-bit hardware stat update helpers.
- MAC/VLAN filters: `i40e_add_filter`, `__i40e_del_filter`, `i40e_sync_vsi_filters`, VLAN correction helpers, broadcast filter handling, overflow promiscuous fallback.
- RSS/queues: `i40e_config_rss_aq`, `i40e_vsi_config_rss`, `i40e_vsi_setup_queue_map`, `i40e_vsi_setup_queue_map_mqprio`.
- Ring lifecycle: descriptor allocation/free, `i40e_configure_tx_ring`, `i40e_configure_rx_ring`, queue enable/disable/wait helpers, `i40e_vsi_start_rings`, `i40e_vsi_stop_rings`.
- Interrupts/NAPI: MSI-X and legacy/MSI configuration, `i40e_intr`, `i40e_msix_clean_rings`, IRQ affinity notifier, IRQ request/free helpers, NAPI enable/disable.
- VSI lifecycle: `i40e_open`, `i40e_close`, `i40e_vsi_open`, `i40e_vsi_close`, `i40e_up`, `i40e_down`, `i40e_up_complete`, `i40e_vsi_reinit_locked`.
- Traffic control/offload: mqprio setup through `i40e_setup_tc`; tc-flower parsing and cloud-filter add/delete via `i40e_setup_tc_cls_flower`.
- DCB paths under `CONFIG_I40E_DCB`: TC discovery, DCB hardware programming, port Tx suspend/resume, VEB/VSI reconfiguration.
- Macvlan/channel offload: `i40e_fwd_add`, `i40e_fwd_del`, channel setup/removal, queue reassignment, subordinate-channel binding.

**Dependencies and integration role:**
- Depends on Linux networking, PCI, DMA, IRQ, NAPI, XDP/AF_XDP, tc flower, bridge/macvlan, and ethtool APIs.
- Depends heavily on i40e-local headers for hardware register definitions, VSI/PF/ring structures, AdminQ commands, diagnostics, virtchnl PF support, XSK support, and tracepoints.
- Uses LIBIE/AdminQ namespace APIs for firmware communication and error formatting, for example `i40e_aq_*`, `libie_aq_str`, and `i40e_aq_rc_to_posix`.
- Integrates with netdev through NDO-style functions: open/close, MTU change, MAC address change, VLAN add/kill, rx mode, tc setup, watchdog timeout, and optional netpoll.
- Integrates with firmware via AdminQ for VSI creation/update/delete, RSS key/LUT programming, MAC/VLAN filters, cloud filters, bandwidth/TC configuration, DCB, PHY/link config, and switch mode.

**Risks and sharp edges:**
- Filter synchronization is concurrency-sensitive: `mac_filter_hash_lock`, temporary add/delete hlists, filter states, refcount adjustment, and retry flags must stay consistent across allocation failures and AdminQ errors.
- Several allocations use `GFP_ATOMIC` while holding locks or in sync paths; failure handling attempts rollback but missed state restoration could desynchronize software filters from firmware.
- Queue and vector indexing is hardware-sensitive: `base_queue`, `alloc_queue_pairs`, XDP ring offsets, MSI-X vector offset-by-one behavior, TC queue offsets, and channel queue reuse all need exact arithmetic.
- Hardware register programming relies on ordering and waits: Tx/Rx queue enable/disable paths use polling, sleeps, and write flushes; timeout paths schedule resets.
- XDP/AF_XDP setup has cleanup requirements: `xdp_rxq_info_reg_mem_model` errors must unregister RXQ info, and down path uses `synchronize_rcu()` before cleaning XDP rings.
- Endianness is explicit and easy to break: hardware contexts and AdminQ structures use `cpu_to_le16`, `le16_to_cpu`, `be16_to_cpu`, `ntohs`, etc.
- Promiscuous fallback for filter overflow changes receive behavior, especially for main VSI; untrusted SR-IOV VFs are explicitly prevented from using this fallback.
- DCB/mqprio/channel code can force PF resets and queue remapping; partial failures reset TC config defaults but may require careful state recovery.
- `i40e_hw_set_dcb_config()` contains a visible `memcmp(&new_cfg, &old_cfg, sizeof(new_cfg))` pattern in this chunk; as written, that compares pointer-sized values, not full config structs.

**Study notes:**
- Read this file around state machines: VSI state bits, PF state bits, filter states, and feature flags drive most control flow.
- The driver separates “software desired state” from “firmware programmed state”; service tasks reconcile pending changes.
- AdminQ calls are the main hardware integration boundary. Most higher-level operations build small command payloads, submit through `i40e_aq_*`, then update cached `vsi->info`, `pf->stats`, or filter state.
- Queue setup proceeds in layers: allocate descriptors, configure VSI/ring hardware context, request IRQs, start queues, enable NAPI/interrupts, then notify netdev carrier/queues.
- TC/mqprio support reuses queues by partitioning the main VSI into channels, then directs tc-flower filters to channel SEIDs.
- The chunk is only the first half of the source file; later reset, probe/remove, netdev ops tables, ethtool hooks, and module init/exit may appear outside this view.
