## `sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_main.c`

This chunk covers much of the Intel i40e PF driver’s main control plane: reset/rebuild, AdminQ event processing, Flow Director, VSI/VEB switch topology, interrupt allocation, RSS/XDP/netdev setup, PCI probe/remove, suspend/resume, PCI error recovery, and module registration.

Important symbols and flows:
- Reset path: `i40e_do_reset_safe`, `i40e_reset_subtask`, `i40e_prep_for_reset`, `i40e_reset`, `i40e_rebuild`, `i40e_reset_and_rebuild`, `i40e_handle_reset_warning`.
- Async service loop: `i40e_service_timer` schedules `i40e_service_task`, which runs reset, MDD, VF reset, watchdog, FDIR, client, filter sync, and AdminQ cleanup subtasks.
- AdminQ event handling: `i40e_clean_adminq_subtask` dispatches link events, VF messages, LLDP/DCB MIB updates, LAN overflow, NVM completions, and unknown events.
- DCB support under `CONFIG_I40E_DCB`: `i40e_dcb_need_reconfig`, `i40e_handle_lldp_event`, link-down single-TC fallback, firmware LLDP status/config.
- Flow Director: filter counts, ATR/SB auto-disable/re-enable, invalid filter deletion, table flush/replay, FDIR VSI setup/teardown.
- Switch model: `i40e_add_vsi`, `i40e_vsi_setup`, `i40e_vsi_release`, `i40e_add_veb`, `i40e_veb_setup`, `i40e_veb_release`, `i40e_fetch_switch_configuration`.
- Netdev integration: `i40e_netdev_ops`, feature toggles, bridge set/get, FDB add, UDP tunnel offload, XDP/AF_XDP setup, RSS config.
- PCI/module integration: `i40e_probe`, `i40e_remove`, PM callbacks, PCI error handlers, `i40e_driver`, `module_init`, `module_exit`.

Configuration and build-time gates:
- `CONFIG_I40E_DCB` enables LLDP/DCB handling and DCB netlink setup.
- `CONFIG_PCI_IOV` gates SR-IOV/VF preparation and restore paths.
- `CONFIG_NET_POLL_CONTROLLER` gates netpoll support.
- Runtime feature bits in `pf->flags`, `pf->state`, and `pf->hw.caps` drive almost every path: MSI-X/MSI, RSS, FD ATR/SB, DCB, SR-IOV, VMDq, iWARP, PTP, recovery mode, remove/suspend/reset state.

Key dependencies:
- Linux PCI, netdev, rtnl, NAPI, XDP, AF_XDP, devlink, ethtool, PM, workqueue/timer, DMA, and interrupt APIs.
- Hardware-facing Admin Queue calls such as `i40e_aq_*`, register access via `rd32`/`wr32`, HMC init/shutdown, PHY/link commands, and NVM reads.
- Internal i40e subsystems visible by call only: VF/Virtchnl, PTP, cloud filters, DCB netlink, debugfs/debug init, client/iWARP API, filter sync, ring setup.

Integration role:
- This is the PF driver’s orchestration layer. It connects PCI device discovery to hardware initialization, allocates queues/interrupts, creates the main VSI/netdev, configures switch/VEB/VSI hardware, handles firmware events, and maintains recovery across resets, suspend/resume, and PCI AER.
- The netdev ops table is the primary Linux networking ABI surface for transmit, MTU, VLAN, TC, VF management, bridge mode, XDP, AF_XDP wakeup, timestamping, and feature negotiation.

Risks and visible sharp edges:
- `i40e_delete_invalid_filter` decrements `fd_udp6_filter_cnt` for `SCTP_V6_FLOW`; that looks inconsistent with the IPv6 user-flow SCTP case, which decrements `fd_sctp6_filter_cnt`.
- `i40e_queue_pair_disable` enters `__I40E_CONFIG_BUSY` but does not call `i40e_exit_busy_conf`; `i40e_queue_pair_enable` clears it. This implies disable/enable may be paired by callers, but standalone failure paths could leave config busy.
- `i40e_rebuild` calls `test_and_clear_bit(__I40E_EMP_RESET_INTR_RECEIVED, ...)` twice in sequence; the second “re-verify eeprom” block will not run if the first block already cleared the bit.
- `i40e_handle_lan_overflow_event` derives a VF index from firmware-provided queue control data and directly indexes `pf->vf[vf_id]`; correctness depends on firmware data and external bounds assumptions not visible in this chunk.
- Reset/rebuild and remove/suspend paths are highly state-bit driven. Ordering of `__I40E_RESET_RECOVERY_PENDING`, `__I40E_IN_REMOVE`, `__I40E_DOWN`, locks, timers, and IRQ teardown is critical.
- `i40e_veb_release` relies on the invariant that a regular VEB with one remaining VSI has that VSI marked `I40E_VSI_FLAG_VEB_OWNER`; otherwise local `vsi` could be unset.

Study notes:
- Read this chunk around three lifecycles: probe startup, service-task steady state, and reset/rebuild recovery.
- Track ownership separately for software objects (`pf->vsi[]`, `pf->veb[]`, rings, q_vectors) and hardware objects (`seid`, `uplink_seid`, AQ-created VSI/VEB).
- Many helpers intentionally continue after non-fatal AQ failures; distinguish “hardware unusable” errors from degraded-feature fallbacks.
- For XDP/RSS/FDIR changes, watch when rings are rebuilt versus when only register/AQ state is updated.
- For ABI behavior, focus on `i40e_netdev_ops`, PCI driver callbacks, PM ops, and SR-IOV hooks, since those define how the kernel calls into this file.
