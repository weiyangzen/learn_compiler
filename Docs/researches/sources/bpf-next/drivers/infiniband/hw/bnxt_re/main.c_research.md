# Research: sources/bpf-next/drivers/infiniband/hw/bnxt_re/main.c

Source group: `group-001973-36d7250b46ca`
Grouped report: `Docs/researches/groups/group-001973-36d7250b46ca_research.md`

## `sources/bpf-next/drivers/infiniband/hw/bnxt_re/main.c`
- Purpose: top-level `bnxt_re` RoCE driver glue. It owns auxiliary-driver probe/remove/suspend/resume, wires the RDMA `ib_device`, bridges to the bnxt Ethernet ULP interface, and stages resource bring-up/teardown around qplib and firmware.
- Important symbols/configuration: `bnxt_re_dev_init()` and `bnxt_re_dev_uninit()` are the core lifecycle paths; `bnxt_re_register_ib()` installs `bnxt_re_dev_ops` and `restrack_ops`; `bnxt_re_hwrm_*()` helpers issue HWRM commands for capabilities, queue config, VNIC, stats contexts, and interface version; `bnxt_re_initialize_dbr_pacing()` / `bnxt_re_pacing_alert()` implement doorbell pacing; `bnxt_re_async_notifier()` handles L2 async events, currently DCB config change.
- Dependencies: heavy coupling to bnxt Ethernet (`bnxt_register_dev`, async events, MSI-X table, VPD, SR-IOV info), qplib subsystems (`qplib_res`, `qplib_rcfw`, `qplib_fp`, `qplib_sp`), RDMA core (`ib_register_device`, sysfs attrs, restrack), and PCI BAR layout/doorbells.
- Integration role: this file is the orchestration layer above qplib. It allocates chip context, CREQ/NQ rings, stats contexts, hardware context tables, debugfs/sysfs exposure, congestion-control defaults, and then publishes the device to the RDMA stack. It also propagates fatal/reset events back upward as `IB_EVENT_*`.
- Risks: init/uninit is flag-driven and order-sensitive; failures in mid-init rely on `BNXT_RE_FLAG_*` cleanup gates. Reset/detach handling mixes firmware-stall semantics with normal remove. Doorbell pacing reads raw BAR registers and schedules work based on FIFO occupancy, so stale offsets or teardown races would be hazardous. Resource-limit logic for PF/VF uses firmware caps plus driver-side caps, so mismatches can silently constrain behavior.
- Study notes: follow the call chain `probe -> add_device -> dev_init -> ib_init` first, then the reverse cleanup path. Separately trace async/error flow through `bnxt_re_stop_irq()`, `bnxt_re_dispatch_event()`, and suspend/resume recovery. The `ib_device_ops` table is the best map of which lower-layer functions implement verbs.
