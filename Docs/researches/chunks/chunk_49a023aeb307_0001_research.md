# Chunk Research: chunk_49a023aeb307_0001

Source path: `sources/linux/drivers/net/ethernet/intel/ice/ice_main.c`
Line range: 1-9670

## Scope

This chunk covers the opening 9,670 lines of the Intel E800 `ice` Ethernet driver's main translation unit. It includes module metadata, global workqueue/static-key setup, most PF/VSI lifecycle code, AdminQ and service-task processing, link/PHY/DDP initialization, PCI probe/remove/suspend/resume/error handlers, XDP and interrupt setup, netdev feature and VLAN handling, queue open/down/statistics flows, RSS helpers, reset rebuild logic, TC flower/mqprio/ETF offload handling, ADQ channel management, and `ice_open()`/`ice_open_internal()`.

The chunk ends at the comment that introduces `ice_stop()`; the `ice_stop()` body and the final `net_device_ops` tables are outside this chunk.

## APIs and Entry Points

- Module and PCI registration:
  - `ice_module_init()` initializes link-speed maps, creates `ice_wq` and `ice_lag_wq`, initializes debugfs, registers `ice_driver`, and registers the subfunction driver.
  - `ice_module_exit()` unregisters the SF driver and PCI driver, exits debugfs, destroys workqueues, and logs unload.
  - `ice_driver` binds the PCI callbacks `ice_probe`, `ice_remove`, `ice_shutdown`, SR-IOV callbacks, PM ops, and PCI error handlers.
  - `ice_pci_tbl` lists supported Intel E810/E82x/E83x device IDs.

- Exported/shared helpers visible in this chunk:
  - `ice_hw_to_dev()` maps `struct ice_hw` back to the parent `struct device`.
  - `netif_is_ice()` recognizes netdevs using the normal or safe-mode ice netdev ops.
  - `ice_schedule_reset()`, `ice_start_service_task()`, `ice_init_pf()`, `ice_deinit_pf()`, `ice_init_dev_hw()`, `ice_init_dev()`, `ice_deinit_dev()`, `ice_load()`, `ice_unload()`, `ice_open()`, `ice_open_internal()`.
  - Datapath/control helpers: `ice_up()`, `ice_down()`, `ice_down_up()`, `ice_vsi_cfg_lan()`, `ice_vsi_open()`, `ice_vsi_open_ctrl()`, `ice_vsi_setup_tx_rings()`, `ice_vsi_setup_rx_rings()`, `ice_get_stats64()`.
  - RSS helpers: `ice_fill_rss_lut()`, `ice_set_rss_lut()`, `ice_set_rss_key()`, `ice_get_rss_lut()`, `ice_get_rss_key()`, `ice_get_rss()`, `ice_set_rss_hfunc()`.
  - XDP helpers: `ice_xdp()`, `ice_prepare_xdp_rings()`, `ice_destroy_xdp_rings()`, `ice_map_xdp_rings()`, `ice_vsi_determine_xdp_res()`.
  - VLAN callbacks: `ice_vlan_rx_add_vid()` and `ice_vlan_rx_kill_vid()`.

- Netdev-facing operations implemented before the ops tables:
  - Address/filtering: `ice_set_mac_address()`, `ice_set_rx_mode()`, `ice_fdb_add()`, `ice_fdb_del()`.
  - Feature negotiation: `ice_set_netdev_features()`, `ice_fix_features()`, `ice_set_features()`, VLAN offload/filtering helpers, loopback toggling.
  - Queue/rate/TC: `ice_set_tx_maxrate()`, `ice_setup_tc()`, `ice_setup_tc_mqprio_qdisc()`, TC flower callbacks, indirect TC block callbacks, ETF TxTime offload.
  - Link/open: `ice_change_mtu()`, `ice_tx_timeout()`, `ice_open()`, `ice_open_internal()`.

## Control Flow

- Probe/load path:
  - `ice_probe()` rejects VFs, optionally performs FLR in kdump kernels, enables the PCI device, maps BAR0, allocates `struct ice_pf`, sets DMA, initializes `struct ice_hw`, sets control-queue lengths, and handles firmware recovery mode specially.
  - Normal probe initializes hardware with `ice_init_hw()`, loads DDP and safe-mode capability overrides through `ice_init_dev_hw()`, gets an adapter object, initializes interrupt/service PF state with `ice_init_dev()`, performs PF software initialization with `ice_init()`, then under devlink lock calls `ice_load()` and `ice_init_devlink()`.
  - `ice_init()` layers PF init, VSI allocation, switch/PF VSI setup, wakeup state, link initialization, driver-version notification, safe-mode VLAN setup or PCI link logging, and starts the service timer.
  - `ice_load()` configures/registers the PF netdev, sets DCBNL, installs initial MAC filters, creates the devlink PF port, registers indirect TC blocks, adds NAPI, initializes PTP/GNSS/DPLL/FDir/DCB/LAG/hwmon/RDMA features, finalizes RDMA, restarts service work, and clears `ICE_DOWN`.
  - Error labels unwind in reverse order but split cleanup across `ice_unload()`, `ice_deinit()`, `ice_deinit_dev()`, `ice_deinit_hw()`, and adapter put paths.

- Remove/shutdown/suspend/resume:
  - `ice_remove()` waits for reset activity, handles recovery-mode teardown, disables SR-IOV resets and frees VFs, removes aRFS when available, tears down dynamic ports/devlink/load state, releases VSIs, configures WoL/magic wake, drops adapter/hardware/device resources, cancels AdminQ waiters, and sets `ICE_DOWN`.
  - `ice_shutdown()` calls remove, then puts the PCI function into D3hot for system poweroff when WoL is enabled.
  - `ice_suspend()` requires nominal PF state, stops service work, unplugs auxiliary/RDMA, marks `ICE_SUSPENDED`, prepares shutdown, configures wake, frees misc/vector interrupts and q_vectors, clears the interrupt scheme, saves PCI state, enables wake, and enters D3hot.
  - `ice_resume()` returns to D0, restores PCI state, re-enables memory, restores interrupt scheme and RDMA, clears `ICE_DOWN`, schedules a PFR reset/rebuild, clears `ICE_SUSPENDED`, restarts service work, and restarts the timer.
  - PCI AER callbacks prepare for reset with `ice_prepare_for_reset()`, test basic device liveness after slot reset, then call `ice_do_reset()`/service restart to recover.

- Service task and event flow:
  - `ice_service_timer()` periodically queues `ice_service_task()` on `ice_wq` unless disabled/already scheduled.
  - `ice_service_task()` reports deferred Tx hang diagnostics, processes reset state first, bails on active reset/suspend/restart-needed, dispatches auxiliary errors and plug/unplug/MTU events, cleans AdminQ, checks media, checks hung queues, syncs filters, handles MDD, updates watchdog stats, then in normal mode processes VFLR, MailboxQ, SidebandQ, aRFS, and FDir flush work.
  - Control queue interrupts set pending bits; `__ice_clean_ctrlq()` drains AdminQ/MailboxQ/SidebandQ events, wakes AdminQ waiters by opcode, and dispatches link, LAN overflow, VF mailbox, firmware log, LLDP MIB, and health status events.
  - `ice_aq_prep_for_event()`/`ice_aq_wait_for_event()`/`ice_aq_check_events()` implement a firmware-event wait list protected by `pf->aq_wait_lock` plus `pf->aq_wait_queue`; reset/removal cancels waiters.

- Reset/rebuild flow:
  - `ice_schedule_reset()` records requested PFR/CORER/GLOBR bits and schedules service work if reset is legal.
  - `ice_misc_intr()` detects GRST OICR events, counts reset types, sets `ICE_RESET_OICR_RECV` plus `ICE_*_RECV`, and marks `hw->reset_ongoing`.
  - `ice_reset_subtask()` either completes firmware/hardware-initiated resets after OICR by preparing, waiting for reset completion, rebuilding, clearing state bits, waking waiters, and resetting VFs, or starts newly requested resets.
  - `ice_prepare_for_reset()` synchronizes misc IRQ, unplugs aux, notifies/disables VFs, flushes switchdev bridge FDB, saves or removes ADQ channel state depending on reset type, detaches netdev, clears switch tables, disables VSIs, prepares PTP/GNSS, clears scheduler state, shuts down control queues, and sets `ICE_PREPARED_FOR_RESET`.
  - `ice_do_reset()` promotes bonded-interface PFR to CORER, triggers hardware reset, handles failure bits, and for PFR immediately rebuilds because PFR has no OICR completion.
  - `ice_rebuild()` reinitializes control queues, reloads SW filter tables or DDP package, clears PF config, reinitializes NVM/caps/MAC/port/scheduler/misc IRQ/FDir/DCB/PTP/GNSS, rebuilds PF and control VSIs, rebuilds ADQ channels for PFR, replays filters/FDir/aRFS/post-reset state, reattaches netdev, restores link/timestamp/RDMA/LAG state, clears reset failure, and queues PTP work. Failures set `ICE_RESET_FAILED` and `ICE_NEEDS_RESTART`.

- Netdev open/down flow:
  - `ice_open()` rejects opens during reset, then calls `ice_open_internal()`.
  - `ice_open_internal()` rejects `ICE_NEEDS_RESTART`, refreshes link info, initializes PHY user settings when needed, configures the PHY if media exists or marks `ICE_FLAG_NO_MEDIA`, then calls `ice_vsi_open()`.
  - `ice_vsi_open()` allocates Tx/Rx descriptors, configures LAN, requests MSI-X queue interrupts, sets real queue counts and NAPI queues for PF/SF VSIs, then finishes with `ice_up_complete()`.
  - `ice_up_complete()` maps MSI-X, starts Rx rings, clears `ICE_VSI_DOWN`, enables NAPI/IRQs, starts netdev queues and carrier when physical link is up, seeds stats, and schedules service work for PF VSIs.
  - `ice_down()` expects `ICE_VSI_DOWN` already set, removes VLAN zero, marks PTP/link/netif down, masks queue interrupts, stops LAN/XDP Tx and Rx rings, disables NAPI/DIM work, cleans Tx/XDP/Rx rings, and reports close failure if stop or VLAN removal failed.

- XDP flow:
  - `ice_xdp()` serializes through `vsi->xdp_state_lock` and supports `XDP_SETUP_PROG` plus `XDP_SETUP_XSK_POOL` only for PF/SF VSIs.
  - `ice_xdp_setup_prog()` validates MTU/frame-size against fragment support, hot-swaps programs when possible, otherwise brings the VSI down, allocates or destroys XDP Tx queues, updates redirect target capabilities, brings the VSI back up, and schedules NAPI for XSK pools.
  - XDP queue allocation consumes PF Tx queue bitmap resources, creates Tx rings and stats, maps XDP rings into q_vectors, updates scheduler LAN queue counts, assigns BPF programs with refcount handling, and uses `ice_xdp_locking_key` when fewer than one XDP Tx queue per CPU exists.

- TC/ADQ flow:
  - `ice_setup_tc()` handles flower block binding, mqprio offload, and ETF TxTime offload.
  - MQPRIO channel mode validates contiguous queue regions, queue counts, link-rate based min/max rates, and RDMA/switchdev/custom-scheduler conflicts, then disables the VSI, rebuilds queue counts, configures TCs, applies TC0 bandwidth, creates channel VSIs for nonzero channel TCs, updates RSS, and re-enables the VSI.
  - ADQ channel creation allocates `struct ice_channel`, creates `ICE_VSI_CHNL` VSIs, ties main VSI rings/q_vectors to channel metadata, adds channel VSIs to FDir profiles, applies per-channel bandwidth limits, tracks `tc_map_vsi`, and decrements available channel queue count.
  - Channel removal deletes channel-specific TC flower filters when requested, deletes ntuple filters, clears ring/vector channel pointers, removes FDir ADQ state, removes scheduler LAN config, deletes channel VSIs, clears TC maps, and resets aggregate TC metadata.

## State and Data Model

- Global/module state:
  - `ice_wq` backs PF service work; `ice_lag_wq` backs LAG work; `ice_xdp_locking_key` is an exported static key toggled when XDP Tx queue sharing requires locking.
  - `debug` configures netif/hardware debug masks; module firmware metadata points at `intel/ice/ddp/ice.pkg`.

- PF state:
  - `pf->state` bitfields drive reset, service scheduling, down/suspended/restart-needed, AdminQ/MailboxQ/Sideband pending events, MDD/VFLR/FDir pending work, media/PHY initialization, and reset preparation/completion.
  - `pf->flags` tracks capabilities and feature state such as advanced DDP features, PTP, DCB, SR-IOV, RSS, FDir, RDMA, LAG, link-down-on-close, no-media, MDD auto-reset, TC MQPRIO, TC flower, MTU changed, aux plug/unplug, safe-mode-adjacent feature availability, and link lenient mode.
  - Queue resource state lives in PF bitmaps `avail_txqs`, `avail_rxqs`, and `txtime_txqs`, protected by `pf->avail_q_mutex`.
  - Control/event state includes `aq_wait_list`, `aq_wait_lock`, `aq_wait_queue`, `reset_wait_queue`, `serv_tmr`, `serv_task`, misc IRQ metadata, LL timestamp IRQ metadata, OICR error accumulation, reset counters, timeout counters, wake reason, supported RXDID bitmap, DDP package state, and adapter/devlink pointers.
  - Feature state links to VF hash table, dynamic port xarrays, SF numbers, eswitch state, bridge mode, devlink port, health reporters, PTP/GNSS/DPLL/RDMA auxiliary state, FDir profiles, LAG, hwmon, and UDP tunnel tables.

- VSI/netdev/ring state:
  - `struct ice_vsi` instances represent PF, control, loopback, SF, VF, and channel VSIs; this chunk creates PF/control/loopback/channel VSIs and rebuilds PF/control/channel types.
  - Netdev state is reflected in `vsi->netdev`, `current_netdev_flags`, feature bits, VLAN state, MAC filter lists, queue counts, TC config, RSS LUT/key/hash function, XDP program/rings, ring arrays, q_vectors, stats baselines, and channel lists/maps.
  - Ring stats are read with `u64_stats_fetch_*` into local snapshots and accumulated into `vsi->net_stats`; PF hardware counters are updated with 32/40-bit stat helpers and `pf->stat_prev_loaded` guards post-reset baselines.
  - Link/PHY state comes from `port_info->phy.link_info`, `curr_user_phy_cfg`, requested speed/FEC/FC fields, NVM default override TLVs, media availability, topology conflicts, and link-down-on-close policy.

- Firmware/hardware state:
  - DDP package loading controls safe mode versus advanced feature availability and also initializes Tx topology and supported Rx descriptor IDs.
  - AdminQ commands configure PHY, RSS, VSI context, VLAN offloads, switch filters, bridge mode, MAC writes for LAA/WoL, LLDP MIB defaults, DCB, FDir, scheduler trees, and queue bandwidth limits.
  - MMIO register access handles OICR, interrupt moderation, queue causes, MDD registers, wake registers, PCI/cacheline state, statistics registers, FDir enable/size registers, and timestamp event registers.

## Dependencies

- Linux kernel subsystems:
  - PCI, devres, DMA API, MSI-X IRQs, PM sleep ops, AER/error handlers, firmware loader, workqueues, timers, wait queues, spinlocks/mutexes, RCU, xarrays, bitmaps, debugfs, PTP, BPF/XDP/XSK, NAPI, netdev, rtnetlink, bridge mode, VLAN, TC flower/mqprio/ETF, flow block/indirect block APIs, devlink, and SR-IOV.

- Internal ice modules and headers:
  - Core hardware/adminq/lib functions from `ice.h`, `ice_base.h`, `ice_lib.h`, `ice_fltr.h`, `ice_dcb_lib.h`, `ice_dcb_nl.h`, `ice_vsi_vlan_ops.h`, `ice_tc_lib.h`, `ice_eswitch.h`, `ice_trace.h`, `ice_sf_eth.h`, `ice_hwmon.h`, and devlink subdirectories.
  - Visible calls depend on many sibling translation units for VSI allocation/rebuild/release, interrupt scheme allocation, queue/ring setup and stop, DCB, FDir/aRFS, SR-IOV/VF messaging, PTP, GNSS/DPLL, RDMA auxiliary device integration, LAG, eswitch/switchdev, devlink health/regions/params, UDP tunnel offloads, VLAN ops, TC flower offloads, XSK pool setup, and hardware AdminQ operations.

- Firmware/device dependencies:
  - Requires a compatible DDP package for full feature mode; failures lead to safe mode with restricted netdev ops/features.
  - Many flows depend on firmware capability bits (`func_caps`, `dev_caps`, `ICE_F_*`) and specific E800/E830 register behavior.
  - Link and PHY configuration depends on media availability, NVM PHY type/default override data, firmware support for default PHY config reporting, and module compliance/lenient mode.

## Risks and Edge Cases

- The reset path is highly stateful. Missed or stale `pf->state` bits can strand the device in `ICE_PREPARED_FOR_RESET`, leave service work disabled, skip rebuild, or force `ICE_NEEDS_RESTART`.
- `ice_prepare_for_reset()` calls `ice_get_main_vsi(pf)->state` after a prior `vsi` lookup can go to `skip`; if no main VSI exists, this visible code path would dereference a null return. It may be protected by broader lifecycle invariants, but the local chunk does not prove it.
- PFR behaves differently from CORER/GLOBR/EMPR because it lacks an OICR completion interrupt. Code that assumes all resets complete through `ICE_RESET_OICR_RECV` will not cover PFR.
- Safe mode intentionally disables advanced features; callers must not assume normal XDP, DCB, FDir, PTP, VLAN offload, or TC behavior when DDP loading fails.
- AdminQ waiters rely on callers preparing before sending firmware commands, allocating `event.msg_buf` large enough when payloads matter, and cancellation on teardown. Timeout/cancel races must be handled by callers.
- Control queue processing bounds each interrupt-service drain with `ICE_DFLT_IRQ_WORK`; pending work is intentionally deferred. High mailbox load and malicious VF detection depend on correct pending-bit rescheduling and watermark handling.
- MAC/filter synchronization uses temporary lists plus `ICE_CFG_BUSY` spin-sleep locking. Allocation failures or switch filter ENOSPC can force promiscuous mode and require retry bits to be preserved.
- VLAN feature constraints are subtle: DVM requires CTAG/STAG filtering together; CTAG/STAG stripping/insertion are mutually exclusive; RXFCS and VLAN stripping have ordering constraints.
- XDP attach/detach changes queue allocation, scheduler LAN config, BPF program refs, q_vector ring lists, and static key state. Error unwinding must keep PF queue bitmaps, `vsi->xdp_rings`, and BPF refs consistent.
- `ice_prepare_xdp_rings()` returns `-ENOMEM` for all failures in several paths, including scheduler config failure, which loses specific error detail.
- `ice_destroy_xdp_rings()` decrements `ice_xdp_locking_key` based on current static-key state, not explicitly on whether this VSI incremented it; correctness depends on paired setup/teardown invariants across VSIs.
- ADQ/mqprio setup rebuilds the main VSI and creates channel VSIs while interacting with TC flower/FDir filters, scheduler trees, RSS, RDMA device locks, and devlink rate trees. Partial failures can remove channels/filters and reset TC metadata.
- `ice_add_vsi_to_fdir()` returns success even if no FDir profile accepted the channel VSI, after logging debug only. This may be intentional best-effort behavior, but channel filter capability then depends on later profile state.
- `ice_set_mac_address()` updates `netdev->dev_addr` before hardware filter operations and rolls back on filter failure, but firmware LAA write failure is logged without returning an error after hardware filters were changed.
- `ice_change_mtu()` writes `netdev->mtu` before `ice_down_up()`. If reopening fails, the MTU value remains changed while resources may be degraded.
- Stats use deltas from previous snapshots after reset. `pf->stat_prev_loaded` prevents initial garbage deltas, but inconsistent timing between ring stats, hardware stats, and resets remains possible.
- PM suspend clears and later rebuilds interrupt/q_vector state. Resume proceeds with reset scheduling even if interrupt/RDMA reinit logged errors, so later service/reset code must tolerate partial restoration.
- `ice_tx_timeout()` escalates recovery levels from PFR to CORER to GLOBR and eventually marks the device unrecoverable; PFC storm detection suppresses reset, so false positives/negatives directly affect availability.
- The chunk boundary cuts off `ice_stop()` after its documentation comment and before any final `net_device_ops` assignment. Netdev operation binding and stop semantics cannot be fully verified from this chunk alone.

## Unresolved Cross-Chunk References

- `ice_stop()` starts at line 9680, outside this chunk; the chunk only includes its leading comment at line 9670. Stop/down semantics and `ndo_stop` behavior need the next chunk.
- The final `ice_netdev_safe_mode_ops` and `ice_netdev_ops` tables are outside this chunk. This chunk implements many callbacks, but the exact callback-to-ndo mapping must be resolved later.
- External implementations for VSI allocation/rebuild/release, queue configuration, IRQ scheme allocation, ring setup/cleanup, SR-IOV/VF handling, PTP/GNSS/DPLL/RDMA/LAG/devlink/hwmon/eswitch/FDir/aRFS/TC flower/XSK/UDP tunnel/VLAN ops are referenced but not defined here.
- Hardware capability definitions, register macros, reset-state helper predicates, `ICE_FLAG_*`/`ICE_*` bit meanings, and `struct ice_pf`/`struct ice_vsi` layouts come from headers and sibling files, not this chunk.
- Whether the apparent `ice_prepare_for_reset()` main-VSI null dereference is reachable depends on initialization invariants established outside this chunk.
- Safe-mode netdev operation details and whether unsupported callbacks are omitted or mapped to safe-mode stubs require the trailing ops table and referenced ethtool setup code.
