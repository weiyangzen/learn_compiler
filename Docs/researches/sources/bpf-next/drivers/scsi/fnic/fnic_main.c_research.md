# Research: sources/bpf-next/drivers/scsi/fnic/fnic_main.c

Source group: `group-003203-8801868c67e1`
Grouped report: `Docs/researches/groups/group-003203-8801868c67e1_research.md`

## `sources/bpf-next/drivers/scsi/fnic/fnic_main.c`
Purpose: top-level driver module and PCI probe/remove path. It initializes caches, workqueues, FC transport integration, adapter resources, and teardown order.

- Important symbols: module params such as `fnic_log_level`, `fnic_fdmi_support`, `io_completions`, `fnic_trace_max_pages`, `fnic_fc_trace_max_pages`, `pc_rscn_handling_feature_flag`; `fnic_host_template`; `fnic_probe()`; `fnic_remove()`; module init/exit functions.
- Initialization flow: probe allocates `struct fnic`, enables PCI, maps BAR0, registers the vNIC, reads config, allocates `Scsi_Host`, selects interrupt mode, allocates vNIC resources and mempools, sets FIP/non-FIP behavior, posts RQ buffers, initializes iport/FDLS/work items, enables queues/device/IRQs, then registers with SCSI and debugfs.
- Dependencies: essentially all local subsystems: interrupt setup, vNIC resource allocation, FDLS/FIP logic, SCSI transport, stats/debugfs, and PCI subsystem model lookup.
- Integration role: central lifecycle owner. It defines global workqueues (`fnic_event_queue`, `fnic_fip_queue`, optional `reset_fnic_work_queue`), slab caches, and list/IDA state shared across all FNIC instances.
- Risks: long error-unwind chain in `fnic_probe()` must stay consistent with resource acquisition order; a debug `dev_info` references `fnic->sw_copy_wq[0].ioreq_table_size` before `fnic_scsi_drv_init()` has allocated those tables, which looks suspicious in the visible code; teardown depends on `stop_rx_link_events` plus `flush_workqueue(fnic_event_queue)` to quiesce asynchronous paths.
- Study notes: this file is the best entry point for repository subset A. Follow probe from PCI bring-up to `fnic_fdls_init()`/`fnic_scsi_drv_init()` to understand subsystem boundaries.
