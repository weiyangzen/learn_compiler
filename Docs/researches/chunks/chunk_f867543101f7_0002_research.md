# Chunk Research: chunk_f867543101f7_0002

Source path: `sources/linux/drivers/net/ethernet/intel/i40e/i40e_main.c`
Line range: 9301-16679

## Scope

This chunk is the second and final slice of `i40e_main.c`. It begins in the middle of `i40e_do_reset()` and runs through driver module exit. The visible code covers reset handling, DCB LLDP events, AdminQ event dispatch, Flow Director recovery, link/watchdog service work, VSI/VEB allocation and reconstruction, interrupt scheme setup, RSS programming, netdev operation callbacks, XDP queue-pair control, PF switch setup, PCI probe/remove, suspend/resume, PCI error recovery, shutdown, and module registration.

The chunk is executable driver code rather than generated data. Most routines coordinate `struct i40e_pf`, `struct i40e_vsi`, `struct i40e_veb`, `struct i40e_hw`, Linux netdev state, PCI resources, firmware AdminQ commands, MMIO registers, timers/workqueues, and optional subsystems such as DCB, SR-IOV, PTP, iWARP, Flow Director, VMDq, XDP, AF_XDP, devlink, and UDP tunnel offload.

## APIs And Entry Points

Visible exported or non-static driver APIs include:

- `i40e_dcb_need_reconfig()` compares old/new DCBX config sections and decides whether a DCB reconfiguration is required.
- `i40e_do_reset_safe()` wraps `i40e_do_reset()` under `rtnl_lock()`.
- `i40e_get_current_fd_count()`, `i40e_get_global_fd_count()`, `i40e_get_current_atr_cnt()`, and `i40e_fdir_check_and_reenable()` expose Flow Director table/counter recovery helpers.
- `i40e_config_rss()`, `i40e_get_rss()`, `i40e_fill_rss_lut()`, and `i40e_reconfig_rss_queues()` configure or query RSS state through AdminQ or direct registers.
- `i40e_get_partition_bw_setting()` and `i40e_set_partition_bw_setting()` read/write partition bandwidth settings.
- `i40e_set_ntuple()` updates Flow Director sideband/n-tuple feature state and reports whether reset is needed.
- `i40e_queue_pair_disable()` and `i40e_queue_pair_enable()` disable/enable one queue pair, including IRQ, NAPI, ring, clean, and stats handling.
- `i40e_is_vsi_uplink_mode_veb()`, `i40e_vsi_setup()`, `i40e_vsi_release()`, `i40e_veb_release()`, `i40e_veb_setup()`, and `i40e_fetch_switch_configuration()` manage switch-tree software/hardware objects.
- `i40e_set_fec_in_flags()` maps firmware FEC bits into driver feature flags.

Major static callbacks and subsystem entry points include:

- Service and event workers: `i40e_service_task()`, `i40e_service_timer()`, `i40e_clean_adminq_subtask()`, `i40e_reset_subtask()`, `i40e_watchdog_subtask()`, `i40e_fdir_reinit_subtask()`, `i40e_handle_mdd_event()`, `i40e_handle_link_event()`, `i40e_handle_lan_overflow_event()`, and, under DCB, `i40e_handle_lldp_event()`.
- Reset/rebuild machinery: `i40e_prep_for_reset()`, `i40e_reset()`, `i40e_rebuild()`, `i40e_reset_and_rebuild()`, `i40e_handle_reset_warning()`, recovery-mode helpers, and switch/VSI/VEB reconstruction helpers.
- Resource setup helpers: `i40e_sw_init()`, `i40e_determine_queue_usage()`, `i40e_init_interrupt_scheme()`, `i40e_restore_interrupt_scheme()`, `i40e_setup_misc_vector()`, `i40e_setup_misc_vector_for_recovery_mode()`, `i40e_vsi_mem_alloc()`, `i40e_vsi_alloc_arrays()`, `i40e_alloc_rings()`, and q-vector allocation routines.
- Netdev callbacks via `i40e_netdev_ops`: open/close/transmit/stat/filter/MTU/VLAN/TC/VF/bridge/BPF/XDP/macvlan/PTP operations. Several callbacks are defined in earlier chunks or other files; this chunk defines feature, tunnel, FDB, bridge, XDP, and feature-check callbacks.
- PCI/module lifecycle: `i40e_probe()`, `i40e_remove()`, `i40e_shutdown()`, `i40e_suspend()`, `i40e_resume()`, PCI error handlers, `i40e_init_module()`, and `i40e_exit_module()`.

## Control Flow

The visible start of `i40e_do_reset()` handles reset requests in priority order. Global and core reset requests write `I40E_GLGEN_RTRIG`; PF reset requests call `i40e_handle_reset_warning()`; PF reset-and-rebuild prepares and rebuilds with `reinit=true`; VSI reinit/down requests iterate VSIs and call `i40e_vsi_reinit_locked()` or `i40e_down()`.

AdminQ event processing is centralized in `i40e_clean_adminq_subtask()`. It clears ARQ/ASQ error bits, allocates an event buffer, drains up to `I40E_AQ_WORK_LIMIT` events, dispatches known opcodes to link handling, VF message processing, DCB LLDP handling, LAN overflow VF reset handling, and NVM completion logging, then reenables AdminQ interrupts.

The periodic service path is `i40e_service_timer()` -> `i40e_service_event_schedule()` -> `i40e_service_task()`. The task skips work during reset recovery or suspend, serializes via `__I40E_SERVICE_SCHED`, runs recovery/filter/reset/MDD/VFLR/watchdog/FDIR/client subtasks in normal mode, limits recovery mode to reset/AdminQ work, clears the scheduling bit, and reschedules if a timer period elapsed or pending bits remain.

Reset recovery flows through `i40e_prep_for_reset()`, `i40e_reset()`, and `i40e_rebuild()`. Preparation notifies VFs, quiesces VSIs, clears XPS state, zeros VSI SEIDs, shuts down AdminQ/HMC, and saves PTP time. Rebuild restores AdminQ, OEM version, capabilities, HMC, DCB settings, PF switch state, link interrupt masks, VEB/VSI topology, cloud/channel filters, MSS workaround, misc IRQs, flow-control drop filter, VSI traffic, promiscuous state, VFs, and firmware driver version. Recovery-mode rebuild is a reduced path that restores only enough capability and interrupt state to keep minimal management functional.

VSI setup begins with uplink/VEB resolution in `i40e_vsi_setup()`, allocates a `struct i40e_vsi`, reserves queue lumps, issues `i40e_add_vsi()`, configures netdev/devlink where needed, registers the netdev, allocates q-vectors and rings, maps rings to vectors, and optionally configures VMDq RSS. Release reverses this: unregister/close netdev, disable IRQs, delete filters, sync deletions, delete hardware element, free q-vectors/netdev/rings/VSI, and potentially release an empty parent VEB.

Probe is the main initialization sequence. It enables PCI memory and DMA, requests BARs, allocates PF state, maps MMIO, initializes hardware identity and AQ locks, handles early reset/recovery detection, initializes shared code/AdminQ, verifies NVM, discovers capabilities, initializes software state, optionally enters recovery-mode setup, initializes HMC, DCB, timer/work, WoL, queue and interrupt schemes, UDP tunnel offload, VSI table, PF switch, FDIR VSI, link interrupt masks, MDD rate limiting, MSS workaround, misc vector, SR-IOV resources, iWARP vector/client registration, firmware version reporting, PCI link reporting, PHY/FEC state, MAC frame size, flow-control drop filter, feature logging, and devlink registration.

Remove/shutdown/suspend paths stop service activity, close client state, quiesce/reset hardware, tear down FDIR/cloud/VFs/VEBs/VSIs/HMC/AdminQ/interrupts, unregister devlink, unmap MMIO, free PF resources, release PCI regions, and disable the PCI device. Resume and PCI error recovery reacquire interrupts, reset/rebuild, and restart the service timer.

## State And Data Effects

- PF state bits gate nearly every path: `__I40E_DOWN`, `__I40E_SUSPENDED`, `__I40E_CONFIG_BUSY`, `__I40E_RESET_RECOVERY_PENDING`, `__I40E_RESET_FAILED`, `__I40E_RECOVERY_MODE`, `__I40E_IN_REMOVE`, `__I40E_SERVICE_SCHED`, AdminQ/MDD/VFLR pending bits, and Flow Director auto-disable/flush bits.
- PF feature flags are initialized and pruned based on hardware capabilities and resource availability: MSI/MSI-X, RSS, DCB, SR-IOV, FDIR ATR/SB, VMDq, iWARP, MFP, PTP, VEPA/VEB mode, WoL, FEC, total-port-shutdown, and link-down-on-close.
- MMIO and firmware AdminQ writes update reset triggers, RSS HENA/LUT/key registers, interrupt enable/dynamic-control registers, queue enable state, PF switch/bridge settings, MAC loopback, UDP tunnel filters, NVM/OEM metadata, MAC frame size, WoL registers, and Flow Director table control.
- VSI state includes queue counts, descriptors, ring/q-vector arrays, XDP program pointer, AF_XDP zero-copy bitmap, RSS user key/LUT, filter hash entries, TC config, netdev pointer/registration status, SEID/ID/uplink, VEB ownership, and queue/vector lump allocations.
- VEB state includes SEID/uplink, bridge mode, bandwidth data, enabled traffic classes, stats index, and `pf->veb[]` membership.
- Reset/rebuild intentionally invalidates hardware SEIDs and reconstructs them from local VSI/VEB topology; filters and cloud/channel state are marked for replay rather than assumed to persist across reset.
- Service timer/workqueue and interrupt allocation are mutable lifecycle state. `i40e_init_module()` creates the global workqueue and registers the PCI driver; `i40e_exit_module()` unregisters and destroys global debug/client/workqueue state.

## Dependencies

- Linux core subsystems: PCI driver and error recovery APIs, PM callbacks, workqueues/timers, rtnl locking, netdev registration and operations, NAPI, XDP/BPF/AF_XDP, UDP tunnel offload, devlink, VLAN/macvlan/FDB/bridge netlink, DMA/MMIO, IRQ/MSI/MSI-X, RCU, ratelimiting, and ethtool/PTP hooks.
- i40e shared-code and firmware APIs: AdminQ commands such as capability discovery, switch/VSI/VEB operations, DCB config, RSS key/LUT, UDP tunnel add/delete, partition bandwidth, PHY capabilities/int masks, MAC loopback/config/address writes, NVM reads, HMC init/config/shutdown, PF reset, and filter-control setup.
- i40e internal modules outside this chunk provide many callees: queue open/close/configuration, interrupt handlers, filter sync, VLAN handling, VF/SR-IOV control, cloud filters, Flow Director filter restore/exit, PTP, client/iWARP integration, devlink, DCB netlink, XSK support, TC offload, ethtool ops, debugfs, and low-level ring cleanup.
- Compile-time conditionals change behavior under `CONFIG_I40E_DCB`, `CONFIG_PCI_IOV`, and `CONFIG_NET_POLL_CONTROLLER`.
- The chunk depends on definitions from headers and earlier file sections for PF/VSI/VEB structs, state/flag bit numbers, macros such as `i40e_pf_for_each_vsi`, helper prototypes, PCI ID table, driver strings, workqueue pointer, and the start of `i40e_do_reset()`.

## Risks And Invariants

- Locking is central. Several paths require RTNL (`i40e_do_reset_safe()`, RSS queue reconfig, bridge setlink, reset/rebuild when `lock_acquired` is false), while VSI/VEB array mutation requires `pf->switch_mutex`, filter hashes use `mac_filter_hash_lock`, and queue-pair reconfiguration serializes through `__I40E_CONFIG_BUSY`.
- `i40e_queue_pair_disable()` sets `__I40E_CONFIG_BUSY` but does not call `i40e_exit_busy_conf()` before returning; the paired enable path clears it. Callers must treat disable/enable as a coupled sequence or future queue config can remain blocked.
- Reset and remove interlock via `__I40E_RESET_RECOVERY_PENDING` and `__I40E_IN_REMOVE`. Missing these checks risks rebuilding while removal is freeing resources.
- Resource accounting uses lump trackers for queues and IRQ vectors. Every successful `i40e_get_lump()` must be matched by an appropriate `i40e_put_lump()` on failure or release, and XDP mode changes double queue-pair allocation needs.
- MSI-X fallback aggressively disables features. Code that assumes RSS/DCB/SR-IOV/FDIR/VMDq/iWARP remains enabled after `i40e_init_interrupt_scheme()` can be wrong.
- Hardware SEIDs are volatile across reset. Local topology (`uplink_seid`, `veb_idx`, VEB ownership) must be valid before rebuild, or `i40e_reconstitute_veb()`/`i40e_add_vsi()` can rebuild an incomplete switch.
- Flow Director counters and software filter lists must stay synchronized. `i40e_delete_invalid_filter()` manually decrements per-flow counters and has a visible SCTP IPv6 case that decrements `fd_udp6_filter_cnt`, which deserves cross-checking with surrounding FDIR accounting.
- The `i40e_veb_release()` local owner pointer is only assigned if a VEB-owner VSI is found. The preceding `n` checks are intended to guarantee this for regular VEBs; any topology corruption could make that assumption unsafe.
- Probe unwind labels free partially initialized resources. Adding new allocations in probe requires placing cleanup in the correct label range, especially across recovery-mode and normal-mode split paths.
- XDP setup swaps `vsi->xdp_prog`, may reset rings, updates ring program pointers, and then drops the old BPF reference. Error handling after the `xchg()` path must preserve consistent program/ring state.
- AdminQ event handling allocates a fixed buffer and reuses it across events; opcode handlers must respect `event.msg_len` and not retain the transient buffer.

## Unresolved Cross-Chunk References

- The chunk begins inside `i40e_do_reset()`; the function signature and first branches start before line 9301 and must be read from the previous chunk for the full reset priority order.
- Many netdev ops in `i40e_netdev_ops` are implemented before this range or in other files, including open/close/xmit/stats/filter/MTU/VLAN/TC/VF/PTP/XDP-xmit/XSK and forwarding callbacks.
- Low-level queue, interrupt, filter, VF, PTP, client/iWARP, devlink, DCB, XSK, cloud filter, and shared-code/AdminQ helpers are referenced but not defined in this chunk.
- Struct field semantics for `struct i40e_pf`, `struct i40e_vsi`, `struct i40e_veb`, `struct i40e_hw`, ring/q-vector objects, and state/flag bit positions require corresponding headers.
- The exact caller contracts for `i40e_queue_pair_disable()`/`i40e_queue_pair_enable()` and XDP setup are outside this chunk and should be checked before changing busy-state or reset behavior.
- The final per-file report must merge this with earlier chunks to capture pre-9301 initialization helpers, filter code, queue operations, IRQ handlers, statistics, and the full beginning of reset handling.
