# Chunk Research: chunk_d8a75ef90c38_0001

Source path: `sources/linux/drivers/net/ethernet/intel/i40e/i40e_main.c`
Line range: 1-9300

## Scope

This chunk is the first, oversized portion of the Intel i40e Ethernet PF driver main source file. It covers module identity, PCI IDs, memory wrappers for shared code, generic resource allocation helpers, service scheduling, Tx timeout escalation, statistics collection, MAC/VLAN filter synchronization, RSS and queue-map setup, VLAN and PVID operations, Tx/Rx ring resource and HMC context programming, interrupt request/config/free paths, queue enable/disable sequencing, VSI quiesce/open/close flows, DCB and mqprio traffic-class reconfiguration, queue-channel and macvlan offload channels, tc flower cloud-filter offload, Flow Director/cloud-filter cleanup, netdev open/close entry points, and only the beginning of `i40e_do_reset()`.

The line range ends at line 9300 in the middle of `i40e_do_reset()`, after the global-reset branch has begun. The reset-dispatch behavior after the `I40E_GLGEN_RTRIG_GLOBR_MASK` write setup is outside this chunk.

## APIs and Entry Points

- Module and global declarations:
  - Defines `i40e_driver_name`, driver string/copyright text, `i40e_pci_tbl`, module metadata, the `debug` module parameter, and the global service workqueue pointer `i40e_wq`.
  - Includes Linux networking/XDP/tc headers plus local i40e headers and defines i40e tracepoints via `CREATE_TRACE_POINTS`.
  - Forward-declares later reset, rebuild, switch setup, interrupt setup, recovery, capabilities, FDIR, VEB bandwidth, and shutdown-mode helpers whose definitions are mostly outside this chunk.

- Shared-code memory and device helpers:
  - `i40e_hw_to_dev()`, `i40e_allocate_dma_mem()`, `i40e_free_dma_mem()`, `i40e_allocate_virt_mem()`, and `i40e_free_virt_mem()` adapt shared-code memory requests to Linux `dma_alloc_coherent()`, `dma_free_coherent()`, `kzalloc()`, and `kfree()`.

- Resource, service, stats, and timeout APIs:
  - `i40e_get_lump()` and `i40e_put_lump()` allocate/free contiguous slots in a generic `i40e_lump_tracking` pile. The FDIR VSI gets a special allocation from the last queue to avoid fragmenting `pf->qp_pile`.
  - `i40e_find_vsi_from_id()` scans PF VSIs by `vsi->id`.
  - `i40e_service_event_schedule()` queues `pf->service_task` unless the PF is down or reset recovery is pending, with recovery-mode exception.
  - `i40e_tx_timeout()` logs ring state, escalates recovery from PF reset to core reset to global reset, and finally marks the device/VSI down.
  - `i40e_get_vsi_stats_struct()`, `i40e_vsi_reset_stats()`, `i40e_pf_reset_stats()`, `i40e_update_eth_stats()`, `i40e_update_stats()`, and the static `i40e_update_vsi_stats()`/`i40e_update_pf_stats()` paths aggregate ring, VSI, VEB, and PF hardware counters with offset/rollover handling.

- MAC/VLAN filter APIs:
  - `i40e_count_all_filters()`, `i40e_count_active_filters()`, `i40e_find_mac()`, `i40e_is_vsi_in_vlan()`, `i40e_add_filter()`, `__i40e_del_filter()`, `i40e_add_mac_filter()`, and `i40e_del_mac_filter()` operate on `vsi->mac_filter_hash` and filter states such as `NEW`, `NEW_SYNC`, `ACTIVE`, `FAILED`, and `REMOVE`.
  - `i40e_set_mac()` is the netdev address-change callback. It updates the software address and filter set under `mac_filter_hash_lock`, then writes LAA/WOL MAC state for the main VSI.
  - `i40e_sync_vsi_filters()` is the main AdminQ synchronization engine for MAC/VLAN filters, broadcast promisc flags, overflow promiscuous fallback, `IFF_PROMISC`, and `IFF_ALLMULTI`.
  - `i40e_sync_filters_subtask()` drains the PF-wide MAC/VLAN sync pending bit across VSIs.

- RSS, queue mapping, VLAN, and PVID APIs:
  - `i40e_vsi_config_rss()` and `i40e_config_rss_aq()` program RSS key/LUT through AdminQ when RSS AQ capability is present.
  - `i40e_vsi_setup_queue_map_mqprio()` and `i40e_vsi_setup_queue_map()` prepare VSI queue maps for mqprio or DCB/default traffic classes.
  - `i40e_change_mtu()` validates MTU against RX buffer and XDP-fragment constraints, updates `netdev->mtu`, and reinitializes a running VSI.
  - `i40e_vlan_stripping_enable()`, `i40e_vlan_stripping_disable()`, `i40e_add_vlan_all_mac()`, `i40e_vsi_add_vlan()`, `i40e_rm_vlan_all_mac()`, `i40e_vsi_kill_vlan()`, `i40e_restore_vlan()`, `i40e_vsi_add_pvid()`, and `i40e_vsi_remove_pvid()` maintain VLAN filter membership, active VLAN bitmaps, and AQ VSI VLAN properties.

- Ring, queue, interrupt, and VSI lifecycle APIs:
  - `i40e_vsi_setup_tx_resources()`, `i40e_vsi_setup_rx_resources()`, and matching free helpers allocate/free descriptor resources for normal rings and XDP Tx rings.
  - `i40e_configure_tx_ring()` and `i40e_configure_rx_ring()` program HMC queue contexts, ring tails, XPS, ATR/PTP flags, AF_XDP pools, XDP RXQ info, RX buffer allocation, and build_skb mode.
  - `i40e_vsi_configure()`, `i40e_vsi_configure_tx()`, `i40e_vsi_configure_rx()`, and `i40e_vsi_config_dcb_rings()` prepare a VSI before it is started.
  - `i40e_vsi_configure_msix()`, `i40e_configure_msi_and_legacy()`, `i40e_enable_misc_int_causes()`, `i40e_irq_dynamic_disable_icr0()`, `i40e_irq_dynamic_enable_icr0()`, `i40e_msix_clean_rings()`, `i40e_intr()`, `i40e_vsi_request_irq()`, `i40e_vsi_disable_irq()`, `i40e_vsi_enable_irq()`, `i40e_vsi_free_irq()`, and `i40e_clear_interrupt_scheme()` manage queue and miscellaneous interrupts.
  - `i40e_control_wait_tx_q()`, `i40e_control_wait_rx_q()`, `i40e_vsi_start_rings()`, `i40e_vsi_stop_rings()`, `i40e_vsi_stop_rings_no_wait()`, and `i40e_vsi_wait_queues_disabled()` implement queue enable/disable sequencing and hardware wait loops.
  - `i40e_up()`, `i40e_down()`, `i40e_up_complete()`, `i40e_vsi_reinit_locked()`, `i40e_vsi_close()`, `i40e_quiesce_vsi()`, `i40e_unquiesce_vsi()`, `i40e_pf_quiesce_all_vsi()`, `i40e_pf_unquiesce_all_vsi()`, `i40e_open()`, `i40e_vsi_open()`, and `i40e_close()` are the visible VSI/netdev bring-up and teardown paths.

- DCB, mqprio, channels, macvlan, and cloud-filter APIs:
  - DCB helpers under `CONFIG_I40E_DCB` compute enabled TC maps, configure VSI/VEB bandwidth, suspend/resume port Tx, program DCB hardware, initialize PF DCB state, and reconfigure all affected VEBs/VSIs.
  - `i40e_set_bw_limit()`, `i40e_update_adq_vsi_queues()`, `i40e_vsi_config_tc()`, `i40e_veb_config_tc()`, and queue-channel helpers build TC/VSI queue-channel arrangements and bandwidth limits.
  - `i40e_fwd_add()` and `i40e_fwd_del()` are macvlan L2 forwarding offload callbacks backed by channel VSIs.
  - `i40e_setup_tc()` and `__i40e_setup_tc()` handle mqprio qdisc and tc block setup.
  - `i40e_add_del_cloud_filter()`, `i40e_add_del_cloud_filter_big_buf()`, `i40e_parse_cls_flower()`, `i40e_configure_clsflower()`, and `i40e_delete_clsflower()` translate tc flower offloads into i40e cloud-filter AdminQ commands.
  - `i40e_fdir_filter_exit()` and `i40e_cloud_filter_exit()` clean software FDIR/cloud-filter state and restore Flow Director sideband flags where applicable.

## Control Flow

- Initialization context in this chunk is mostly declaration and helper setup. The actual `pci_driver` probe/remove/module init paths are later in the file and outside this range.
- Normal netdev open flow is:
  1. `i40e_open()` rejects testing/bad EEPROM states, forces link up, then calls `i40e_vsi_open()`.
  2. `i40e_vsi_open()` allocates Tx/Rx descriptors, configures VSI filters/VLAN/DCB/ring contexts, requests IRQs, sets real queue counts, then calls `i40e_up_complete()`.
  3. `i40e_up_complete()` programs interrupt mode, starts Rx then Tx queues, clears `__I40E_VSI_DOWN`, enables NAPI/IRQs, starts netdev queues if link is up, restores FDIR SB filters for FDIR VSI, and schedules client service.
- Normal close/down flow is:
  1. `i40e_close()` calls `i40e_vsi_close()`.
  2. `i40e_vsi_close()` sets the VSI down and invokes `i40e_down()` if needed, frees IRQs and descriptor resources, resets cached netdev flags, and requests client service/reset notification.
  3. `i40e_down()` turns carrier/Tx off, disables IRQs, stops rings, optionally forces link down, disables NAPI, and cleans Tx/XDP/Rx rings.
- Filter synchronization is deferred:
  - Address/VLAN/netdev flag changes set `I40E_VSI_FLAG_FILTER_CHANGED` and `__I40E_MACVLAN_SYNC_PENDING`, then schedule the service task.
  - `i40e_sync_vsi_filters()` serializes per-VSI sync using `__I40E_VSI_SYNCING_FILTERS`, builds temporary add/delete lists under `mac_filter_hash_lock`, drops the lock while issuing AdminQ batches, then reconciles software filter states and promisc overflow state.
  - Broadcast filters are not sent through normal MAC filter add/delete arrays; they toggle VSI broadcast promiscuous settings.
- Interrupt flow is split by mode:
  - MSI-X queue interrupts use per-q-vector handlers that schedule NAPI.
  - MSI/legacy and MSI-X miscellaneous interrupts use `i40e_intr()`, which reads/updates `PFINT_ICR0`, masks causes, sets PF state bits for AdminQ, MDD, VFLR, reset, PTP, and critical errors, then schedules the service task and reenables ICR0 as appropriate.
- Queue/channel/TC reconfiguration quiesces live traffic:
  - MTU changes call `i40e_vsi_reinit_locked()`, which waits for `__I40E_CONFIG_BUSY`, downs and ups the VSI, then clears the busy bit.
  - DCB and mqprio changes quiesce VSIs, update hardware scheduler/VSI contexts, potentially create or remove channel VSIs, and unquiesce on success or reset/default TC config on failure.
  - `i40e_create_queue_channel()` may switch VEPA to VEB mode and trigger a PF reset before creating channel VSIs.
- Reset flow is only partially visible. `i40e_tx_timeout()`, DCB failures, interrupt critical events, channel setup, and `i40e_vsi_open()` failures can set reset request bits or call `i40e_do_reset()`. The actual reset decision tree is split at the chunk boundary.

## State and Data Model

- PF state is represented by bitfields in `pf->state` and `pf->flags`, including down/reset recovery, timeout recovery, AdminQ/MDD/VFLR events, DCB/TC/misc capabilities, promisc state, service requests, and port suspension.
- VSI state includes `vsi->state` bits, `vsi->flags`, queue counts, base queue/vector IDs, `tc_config`, RSS key/LUT pointers, active VLAN bitmap, PVID/VSI AQ info, FDIR/cloud/channel lists, macvlan forwarding bitmaps, and netdev link/speed cache.
- MAC filters live in `vsi->mac_filter_hash` and transition through software states before being reflected in firmware. `vsi->has_vlan_filter`, `active_filters`, and `promisc_threshold` summarize filter state for VLAN mode and overflow-promisc policy.
- Ring state spans software descriptors, DMA addresses, queue indices, q_vectors, DCB TC, AF_XDP pool association, XDP RXQ registration, tail MMIO pointers, HMC queue contexts, and per-ring stats protected by `u64_stats_sync`.
- Hardware stats are read from MMIO registers with first-read offsets and rollover handling because device counters are not reset by PF reset.
- DCB/mqprio/channel state is distributed across PF DCBX config, VSI TC queue maps, VEB/VSI bandwidth state, per-channel SEIDs, queue ownership (`ring->ch`), and TC-to-SEID maps.
- Cloud filters are held in `pf->cloud_filter_list` with cookie lookup and are mirrored to firmware through normal or big-buffer cloud-filter AQ commands.

## Dependencies

- Linux kernel networking, PCI, interrupt, NAPI, XDP/AF_XDP, tc flower, mqprio, VLAN, RCU, DMA, workqueue, timer/jiffies, and netpoll APIs.
- i40e shared-code and local driver APIs from `i40e.h`, `i40e_devids.h`, `i40e_diag.h`, `i40e_lan_hmc.h`, `i40e_virtchnl_pf.h`, `i40e_xsk.h`, and `i40e_trace.h`.
- AdminQ operations such as `i40e_aq_add_macvlan_v2()`, `i40e_aq_remove_macvlan_v2()`, `i40e_aq_update_vsi_params()`, `i40e_aq_set_rss_key()`, `i40e_aq_set_rss_lut()`, `i40e_aq_config_vsi_tc_bw()`, `i40e_aq_config_switch_comp_ets()`, cloud-filter AQ calls, port suspend/resume, PHY capability/config calls, and switch config calls.
- MMIO register definitions and helpers such as `rd32()`, `wr32()`, `rd64()`, `i40e_flush()`, `I40E_QTX_ENA()`, `I40E_QRX_ENA()`, `I40E_QINT_*`, `I40E_PFINT_*`, `I40E_GLV_*`, `I40E_GLPRT_*`, and `FIELD_GET/PREP`.
- Cross-file helpers for Tx/Rx descriptor allocation/free/cleaning, XDP/XSK zero-copy, FDIR programming, DCB hardware programming, AQ error conversion/stringification, PF/VSI iteration, capability queries, reset/rebuild, and client notifications.

## Risks

- The filter sync path drops `mac_filter_hash_lock` while issuing firmware commands, so correctness relies on temporary wrapper lists, filter states, `__I40E_VSI_SYNCING_FILTERS`, and rollback helpers. Mistakes here can leak filters, leave stale netdev address refcounts, or force persistent overflow promiscuous mode.
- Several hardware operations are best-effort with logged errors rather than hard failure, especially default MAC filter removal, promisc toggles, VLAN stripping changes, and some delete paths. Later code may continue with hardware/software state divergence.
- Queue enable/disable relies on polling hardware state bits. Timeout handling often escalates to reset; changing wait ordering can cause hangs, packet loss, or reset storms.
- XDP/AF_XDP setup has tight ordering requirements: XDP RXQ registration, mem-model registration, buffer allocation, pool association, and cleanup on failure must stay matched.
- DCB/mqprio/channel logic can quiesce interfaces, suspend port Tx, mutate queue maps, create/delete channel VSIs, and trigger PF resets. Partial failure paths reset TC config or free channels, but state is spread across PF, VSI, channel, ring, netdev, and firmware.
- `i40e_validate_mqprio_qopt()` converts byte rates to Mbit/s and compares aggregate max rate to link speed. Unit mistakes around `I40E_BW_MBPS_DIVISOR` and `I40E_BW_CREDIT_DIVISOR` would silently misprogram bandwidth limits.
- Cloud-filter support rejects many match shapes and disables/restores Flow Director sideband state in some paths. Unsupported masks or overlapping FDIR/cloud state can return errors after partially changing flags unless carefully audited.
- `i40e_hw_set_dcb_config()` appears to call `memcmp(&new_cfg, &old_cfg, sizeof(new_cfg))`, comparing pointer variables rather than the pointed-to configs. If intentional or fixed elsewhere should be verified; as written in this chunk it is a suspicious no-change check.
- `i40e_netpoll()` calls `i40e_intr(pf->pdev->irq, netdev)` in non-MSI-X mode, while `i40e_intr()` expects `data` to be a `struct i40e_pf *`. This may be guarded by build/config or historical code assumptions, but it is a visible type-risk in this chunk.
- The range ends mid-function inside reset dispatch, so any conclusions about reset sequencing are incomplete without the next chunk.

## Unresolved Cross-Chunk References

- `i40e_do_reset()` begins at line 9281 and continues past line 9300. The PF/core/global reset branches, locking behavior, and calls to `i40e_prep_for_reset()`, `i40e_reset_and_rebuild()`, `i40e_reset()`, or service scheduling must be resolved in the following chunk.
- Forward declarations at the top for reset/rebuild, switch setup, interrupt restoration, recovery mode, capabilities, FDIR setup, VEB bandwidth, and total-port-shutdown mode are not defined in this chunk or are only referenced here.
- The service task that consumes many state bits set in this chunk is outside the requested range, so AdminQ event, MDD, VFLR, reset, watchdog, and client-service follow-through are unresolved.
- Probe/remove/module init paths that allocate `pf`, initialize `i40e_wq`, register netdev ops, set `netdev_ops`, initialize lists/locks, and create the first VSI are outside this chunk.
- Many helpers used here are defined in other i40e files or later in this file, including descriptor allocation/free, XDP/XSK helpers, DCB hardware helpers, Flow Director input-set programming, AQ wrappers, capability queries, and VSI/VEB setup.
