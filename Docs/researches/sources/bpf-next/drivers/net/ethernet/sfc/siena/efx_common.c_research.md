# Research: sources/bpf-next/drivers/net/ethernet/sfc/siena/efx_common.c

Source group: `group-002644-fde9f5f5b6d7`
Grouped report: `Docs/researches/groups/group-002644-fde9f5f5b6d7_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/efx_common.c`
- Purpose: shared Siena runtime logic for MAC/port reconfiguration, datapath start/stop, monitoring, resets, stats, PCI BAR/DMA setup, sysfs MCDI logging, PCI error recovery, and feature checks.
- Important symbols: reset workqueue helpers, `efx_siena_start_all()/stop_all()`, `efx_siena_reset*()`, `efx_siena_init_struct()/fini_struct()`, `efx_siena_init_io()/fini_io()`, `efx_siena_features_check()`, `efx_siena_change_mtu()`.
- Dependencies: central coordinator across netdev, workqueues, PCI, MCDI, channel control, type callbacks, PTP, filters, and self-test async hooks.
- Integration role: this file is the operational core beneath `efx.c`; it turns registered objects into a working datapath and handles recovery when the device, firmware, or PCI bus misbehaves.
- Risks: reset sequencing is lock-sensitive (`mac_lock`, `filter_sem`, RTNL) and state-sensitive (`STATE_*`, `reset_pending`); datapath sizing changes MTU/XDP/scatter behavior together; PCI error handling forces full stop/reset semantics.
- Study notes: understand the pairings: `start_all/stop_all`, `reset_down/reset_up`, `init_io/fini_io`, `init_struct/fini_struct`. The state machine around `reset_pending` and `STATE_READY/RECOVERY/DISABLED` is the main control plane.
