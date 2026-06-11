## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_main.c`

**Purpose:**  
Main Linux PCI/netdev driver implementation for Intel E800 `ice` Ethernet devices. This chunk covers module registration, PCI probe/remove/shutdown, PF/VSI lifecycle, service task orchestration, reset/rebuild flows, AdminQ/Mailbox/Sideband event handling, link/PHY/DDP initialization, XDP setup, VLAN/netdev feature management, interrupt setup, statistics, TC/mqprio/flower integration, and suspend/resume/error recovery paths.

**Important symbols/configuration:**
- Module metadata: `DRV_SUMMARY`, `ICE_DDP_PKG_FILE`, `MODULE_FIRMWARE`, `MODULE_IMPORT_NS`, `debug` module parameter.
- Global workqueues: `ice_wq`, exported `ice_lag_wq`.
- XDP static key: `DEFINE_STATIC_KEY_FALSE(ice_xdp_locking_key)`.
- PCI driver objects: `ice_pci_tbl`, `ice_pm_ops`, `ice_pci_err_handler`, `ice_driver`.
- Module entry/exit: `ice_module_init`, `ice_module_exit`.
- Probe/load lifecycle: `ice_probe`, `ice_init_dev_hw`, `ice_init_dev`, `ice_init`, `ice_load`.
- Teardown lifecycle: `ice_remove`, `ice_unload`, `ice_deinit`, `ice_deinit_dev`.
- Reset/rebuild: `ice_schedule_reset`, `ice_reset_subtask`, `ice_prepare_for_reset`, `ice_do_reset`, `ice_rebuild`.
- Service task: `ice_service_task`, `ice_service_timer`, `ice_service_task_schedule`, stop/restart helpers.
- Control queues: `__ice_clean_ctrlq`, `ice_clean_adminq_subtask`, `ice_clean_mailboxq_subtask`, `ice_clean_sbq_subtask`, `ice_aq_prep_for_event`, `ice_aq_wait_for_event`.
- Netdev operations helpers visible here include MAC change, RX mode sync, VLAN add/remove, feature negotiation, MTU change, stats, open/up/down.
- XDP path: `ice_xdp`, `ice_xdp_setup_prog`, `ice_prepare_xdp_rings`, `ice_destroy_xdp_rings`, `ice_map_xdp_rings`.
- TC/ADQ path: `ice_setup_tc`, mqprio validation/setup, channel creation/removal/rebuild, indirect flower callbacks.

**Dependencies and integration role:**
- Depends heavily on Linux PCI, netdevice, NAPI, MSI-X, firmware loading, devlink, rtnetlink, TC flower/mqprio/ETF, XDP/XSK, PTP, DCB, SR-IOV/VF mailbox, and power management APIs.
- Integrates with device firmware through AdminQ commands such as PHY caps/config, DDP package load, RSS config, VSI updates, LLDP MIB, MAC writes, and control queue event processing.
- DDP package loading is central: failure clears advanced features and places the driver into safe mode. Safe mode uses reduced netdev/XDP behavior and relaxed VLAN handling.
- The service task is the main deferred execution hub. Interrupts set state bits; the workqueue drains AdminQ/Mailbox/SBQ, handles resets, filter sync, media checks, MDD, VFLR, stats, aRFS, and FDir cleanup.
- Reset handling is state-bit driven. PFR may rebuild immediately; CORER/GLOBR/EMPR rely on OICR notification and post-reset rebuild.
- VSI is the main networking abstraction. PF VSI setup leads to netdev allocation/registration; channel/control/loopback VSIs are created for ADQ/FDir/internal use.
- XDP adds extra Tx rings, maps them to vectors, updates scheduler queue counts, and coordinates BPF program reference ownership.

**Risks and sharp edges:**
- Many flows rely on state bits and ordering (`ICE_CFG_BUSY`, `ICE_SERVICE_SCHED`, reset bits, `ICE_VSI_DOWN`). Incorrect ordering can race service work, reset, queue rebuild, or feature changes.
- Several loops wait on busy bits with sleeps; some have bounded timeout, others spin until clear. Dead or forgotten bit clears could stall operations.
- Reset/rebuild is complex and non-atomic across firmware, queues, interrupts, DCB/PTP/GNSS/FDir/RDMA/LAG. Partial failures set `ICE_NEEDS_RESTART`.
- XDP ring lifecycle uses RCU freeing, static branch reference counting, scheduler reconfiguration, and BPF program refcounting. Error paths must preserve queue bitmaps and avoid double-put.
- VLAN feature handling has mutual exclusion rules between CTAG/STAG offloads and filtering. `ice_fix_features` centralizes constraints; bypassing it elsewhere would risk invalid VSI context.
- Control queue event copying only copies buffers when destination capacity is sufficient; callers waiting for AdminQ events must preallocate correctly.
- MDD handling can reset VFs depending on private flag state. Register clear values vary (`0xffff`, `0xffffffff`, `U32_MAX`) and are hardware-specific.
- Suspend/resume tears down interrupt scheme and q_vectors, then schedules reset/rebuild. Any feature depending on vectors/NAPI must tolerate that lifecycle.
- Error paths mix `devm_*` resources, explicit frees, RCU frees, and firmware resources. Lifetime assumptions are important when editing.

**Study notes:**
- Start with lifecycle order: `ice_probe` → `ice_init_hw` → DDP/init caps → interrupt scheme/service task → PF switch/VSI setup → `ice_load` netdev/devlink/features.
- Treat `ice_service_task` as the operational center; most asynchronous events become state bits consumed there.
- Understand the distinction between PF-level state bits and VSI-level state bits before modifying resets, opens, feature changes, or queue reconfiguration.
- For packet datapath setup, follow `ice_open_internal` → `ice_vsi_open` → ring setup → `ice_vsi_cfg_lan` → IRQ request → `ice_up_complete`.
- For DDP/safe mode behavior, trace `ice_request_fw`, `ice_init_ddp_config`, `ice_load_pkg`, `ice_is_safe_mode`, `ice_set_safe_mode_caps`, and safe-mode netdev/XDP ops.
- For TC/ADQ, study mqprio validation first; channel VSIs are layered on top of the PF VSI and must be rebuilt/replayed after PFR.
- For XDP, note that queue availability, CPU count, and static key locking behavior determine whether one XDP Tx ring per CPU is available.
