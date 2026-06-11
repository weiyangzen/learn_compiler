# Research: sources/bpf-next/drivers/scsi/qedf/qedf_main.c

Source group: `group-003255-df3d8acbd7a8`
Grouped report: `Docs/researches/groups/group-003255-df3d8acbd7a8_research.md`

## `sources/bpf-next/drivers/scsi/qedf/qedf_main.c`
Purpose: main FCoE offload driver implementation for QLogic/Marvell FastLinQ adapters. It owns PCI probe/remove, libfc/libfcoe/scsi host integration, LL2 frame transport, connection offload/upload, interrupt/completion handling, NPIV vport lifecycle, error recovery, and firmware/driver telemetry callbacks.

Important symbols/configuration:
- Module params shape runtime behavior: `dev_loss_tmo`, `fipvlan_retries`, `fallback_vlan`, `default_prio`, `queue_depth`, `max_lun`, `link_down_tmo`, `retry_delay`, `dcbx_no_wait`, `enable_recovery`, debug/dump toggles.
- Core callbacks/templates: `qedf_cb_ops`, `qedf_host_template`, `qedf_lport_template`, `qedf_fc_transport_fn`, `qedf_fc_vport_transport_fn`, `qedf_pci_driver`.
- Major state machines: link/DCBX/FIP VLAN handling (`qedf_link_update`, `qedf_handle_link_update`, `qedf_link_recovery`), rport offload lifecycle (`qedf_rport_event_handler`), recovery (`qedf_recovery_handler`), CQE processing (`qedf_process_cqe`), LL2 send/receive (`qedf_xmit`, `qedf_ll2_rx`, `qedf_recv_frame`).
- Firmware resource setup: status blocks, global queues, BDQ/PBLs, per-rport SQs, PF params via `qed_ops`.

Dependencies:
- Tight coupling to kernel SCSI/libfc/libfcoe/FC transport and to `qed` firmware ops (`qed_fcoe_ops`, LL2/common callbacks).
- Uses PCI, DMA-coherent memory, MSI-X, phylink capability bitmaps, workqueues, completions, RCU, krefs, mempools.

Integration role:
- Bridges Linux FC stack traffic to hardware offload sessions. Control-plane frames may go through LL2/FIP, while established sessions are offloaded to firmware queues. Probe wires the adapter into both PCI and FC/SCSI subsystems; remove/recovery unwinds that stack carefully.

Risks:
- Cleanup/error paths are dense and multi-stage; `qedf_prepare_sb()` always returns `0` even on allocation failure after `goto err`, which looks like a latent bug in probe error handling.
- Many races are managed by flags/atomics/workqueues; link/recovery/unload overlap is a major correctness hotspot.
- Some waits are fixed-time polling (`msleep` loops for FCF selection, uploads, STAG), so recovery latency and timeout sensitivity matter.
- Frame filtering and offload session lookup depend on correct FC/MAC/VLAN state; mismatches silently drop traffic.

Study notes:
- Read this as four subsystems: probe/resource setup, link/FIP discovery, rport/session offload, and IRQ/CQE fastpath.
- `qedf_xmit` and `qedf_recv_frame` are the clearest data-path entry points.
- Recovery mode intentionally preserves some OS objects while reinitializing hardware-facing state; compare `__qedf_probe(...RECOVERY)` vs normal probe/remove paths.
