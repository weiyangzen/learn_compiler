# Research: sources/bpf-next/drivers/infiniband/hw/cxgb4/device.c

Source group: `group-001976-db04570b7809`
Grouped report: `Docs/researches/groups/group-001976-db04570b7809_research.md`

## `sources/bpf-next/drivers/infiniband/hw/cxgb4/device.c`
- Purpose: module/device lifecycle and cxgb4 ULD integration. It allocates the RDMA device, initializes resource pools, wires receive/control/state-change callbacks, exposes debugfs, and handles doorbell flow-control recovery.
- Important symbols/configuration: module params `allow_db_fc_on_t5`, `allow_db_coalescing_on_t5`, `c4iw_wr_log`, `c4iw_wr_log_size_order`; ULD registration block `c4iw_uld_info`; lifecycle functions `c4iw_alloc`, `c4iw_dealloc`, `c4iw_rdev_open`, `c4iw_rdev_close`, `c4iw_uld_state_change`; debugfs helpers `setup_debugfs`, `wr_log_show`, `stats_show`, `qp_open`, `ep_open`, `stag_open`.
- Dependencies: cxgb4 ULD API (`cxgb4_register_uld`, `rx_handler`, `state_change`, `control`), BAR2/OCQ MMIO mapping, xarrays for QPs/CQs/MRs/endpoint IDs, and RDMA device registration work (`reg_workq`, `c4iw_register_device`).
- Integration role: top-level adapter binding layer. `c4iw_uld_rx_handler()` receives CPL/FW traffic from the NIC and dispatches into `c4iw_handlers[]`; `c4iw_uld_control()` handles doorbell-full/empty/drop notifications and coordinates queue stop/resume/recovery.
- Risks: doorbell recovery is complex and cross-cuts all QPs. `stop_queues()`, `resume_queues()`, and `recover_queues()` manipulate shared state under xarray locks plus per-QP locks; failure in `cxgb4_sync_txq_pidx()` is treated as fatal. Debugfs dump code explicitly admits races because it snapshots mutable objects without stable pinning.
- Study notes: this file is the best entry point for overall architecture. Follow `c4iw_uld_state_change(CXGB4_STATE_UP)` to see creation order, then `c4iw_uld_rx_handler()` to see how incoming CPL/FW traffic reaches CM/CQ/event code.
