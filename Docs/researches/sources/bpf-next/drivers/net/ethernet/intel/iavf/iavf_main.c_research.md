# Research: sources/bpf-next/drivers/net/ethernet/intel/iavf/iavf_main.c

Source group: `group-002492-aa974734c119`
Grouped report: `Docs/researches/groups/group-002492-aa974734c119_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/iavf/iavf_main.c`
- Purpose: main VF driver implementation: probe/remove, startup state machine, AQ/watchdog/reset orchestration, queue/vector allocation, netdev ops, VLAN/MAC/filter management, RSS setup, TC offload plumbing, and feature negotiation.
- Important symbols/configuration:
  - Driver identity: `iavf_driver_name`, `iavf_pci_tbl`, module metadata, `iavf_driver`.
  - Error translation: `iavf_status_to_errno()`, `virtchnl_status_to_errno()`.
  - Work/state engine: `iavf_watchdog_step`, `iavf_watchdog_task`, `iavf_process_aq_command`, `iavf_reset_step`, `iavf_adminq_task`, `iavf_finish_config`.
  - Queue/interrupt lifecycle: `iavf_alloc_queues`, `iavf_set_interrupt_capability`, `iavf_alloc_q_vectors`, `iavf_map_rings_to_vectors`, `iavf_request_{misc,traffic}_irqs`, `iavf_configure_{tx,rx}`.
  - Netdev lifecycle: `iavf_open`, `iavf_close`, `iavf_down`, `iavf_change_mtu`, `iavf_set_features`, `iavf_fix_features`, `iavf_setup_tc`.
  - Filter management: MAC/VLAN helpers, cloud filter parsing from flower, TC-U32 to raw FDIR translation, FDIR restore/disable on open/down/reset.
  - RSS/PTP/QoS: `iavf_init_rss`, `iavf_config_rss`, advanced queue shaper callbacks, PTP capability negotiation and timestamp config wiring.
- Dependencies/configuration:
  - Pulls in `iavf.h`, `iavf_ptp.h`, `iavf_prototype.h`, tracepoints, linux netdev locking, and many kernel networking subsystems.
  - Most runtime operations are deferred through `adapter->aq_required` flags and handled asynchronously by watchdog/adminq workers.
  - Uses ordered workqueue, multiple spinlocks, waitqueues, NAPI, MSI-X, PCI, DMA, and virtchnl admin queue services.
- Integration role:
  - Central coordinator for the whole VF: all ethtool, TC, RSS, VLAN, FDIR, and reset behavior eventually funnels through this file.
  - It is the consumer of AQ flags raised by `iavf_ethtool.c` and the owner of list/state cleanup semantics referenced by `iavf_fdir.c`.
- Risks:
  - State handling is complex and heavily asynchronous; correctness depends on `adapter->state`, `aq_required`, `current_op`, and several flag bits staying in sync across workqueue contexts.
  - `iavf_close()` temporarily strips/restores AQ flags to avoid deadlock/order issues; this is subtle and easy to regress.
  - Reset paths preserve and replay multiple filter/config classes; partial failures can disable the VF entirely via `iavf_disable_vf()`.
  - Feature gating is capability-sensitive and intertwined: VLAN stripping/insertion, CRC stripping, NTUPLE/FDIR, ADQ, and advanced RSS all affect what netdev advertises and can accept.
- Study notes:
  - Best reading order is startup state machine, then AQ command dispatcher, then open/close/reset, then feature/filter helpers.
  - `adapter->aq_required` is effectively a command queue encoded as bits; understanding which functions set each bit is key to following control flow.
