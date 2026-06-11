# Research: sources/bpf-next/drivers/scsi/scsi.c

Source group: `group-003272-024deba5fe21`
Grouped report: `Docs/researches/groups/group-003272-024deba5fe21_research.md`

## `sources/bpf-next/drivers/scsi/scsi.c`
Purpose: core SCSI midlayer implementation for command completion, queue-depth management, VPD fetching/caching, REPORT SUPPORTED OPERATION CODES probing, CDL detection/enabling, device reference management, device iteration, and subsystem init/exit.

Important symbols/configuration: global `scsi_logging_level` with optional logging helpers; `scsi_finish_command()` is a key completion path that unblocks device/target/host and forwards to upper drivers plus `scsi_io_completion()`; queue management uses `scsi_device_max_queue_depth()`, `scsi_change_queue_depth()`, `scsi_track_queue_full()`; VPD path is `scsi_vpd_inquiry() -> scsi_get_vpd_size() -> scsi_get_vpd_page()/scsi_attach_vpd()`; command capability probing uses `scsi_report_opcode()` and `scsi_cdl_check()`.

Dependencies: central consumer of many SCSI core/private headers and helper functions defined elsewhere (`scsi_execute_cmd`, `scsi_mode_sense`, `scsi_io_completion`, `scsi_*_init_*`, tracing, sysfs, netlink).

Integration role: this is shared midlayer infrastructure every LLDD and upper SCSI driver relies on. It exports numerous symbols to drivers and initializes the subsystem with `subsys_initcall(init_scsi)`.

Risks: VPD and RSOC support paths are defensive because devices misreport sizes or choke on queries; queue-depth changes rely on `budget_map` presence and memory ordering (`wmb()`); CDL enablement changes device mode pages and has ATA-specific behavior, so it is more stateful than a pure capability probe.

Study notes: for this subset, prioritize `scsi_finish_command()`, queue-depth logic, VPD caching, and lookup/reference helpers because low-level drivers in this group feed into those APIs.
