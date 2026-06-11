# Research: sources/bpf-next/drivers/s390/scsi/zfcp_sysfs.c

Source group: `group-003165-8ccead43cb97`
Grouped report: `Docs/researches/groups/group-003165-8ccead43cb97_research.md`

## `sources/bpf-next/drivers/s390/scsi/zfcp_sysfs.c`
- Purpose: sysfs surface for zfcp adapters, ports, units, and SCSI devices, including status reporting, recovery controls, rescan/remove actions, latency metrics, diagnostics, and shost utilization data.
- Important symbols/macros: attribute generators `ZFCP_DEV_ATTR`, `ZFCP_DEFINE_ATTR*`, `ZFCP_DEFINE_LATENCY_ATTR`, `ZFCP_DEFINE_SCSI_ATTR`, `ZFCP_SHOST_ATTR`; global `DEFINE_MUTEX(zfcp_sysfs_port_units_mutex)` coordinates port/unit removal versus unit creation and `sdev_init`.
- Core behaviors: writable `failed` attributes trigger ERP reopen/reset flows; `port_rescan` schedules and flushes `scan_work`; `port_remove` validates port quiescence before list removal and `device_unregister`; latency attributes expose/reset min/max/sum/counter fields under `latencies.lock`; diagnostics expose FC security, B2B credit, and SFP data from cached diagnostic buffers.
- Dependencies: zfcp ERP, diagnostics, FSF exchange helpers, SCSI host/device conversion helpers, `zfcp_unit_*`, `zfcp_ccw_adapter_by_cdev()`, and FC security formatting utilities.
- Integration role: operational control plane for admin-triggered recovery, scanning, and telemetry across the zfcp stack.
- Risks: several store paths act synchronously and can block on ERP or work flushing; `port_remove` uses a sentinel `units == -1` state under a mutex to block concurrent additions; correctness depends on documented lock order (`scan_mutex` before `zfcp_sysfs_port_units_mutex`) and host lock scanning.
- Study notes: many “legacy-looking” read-only attributes hardcode `0` for shared/readonly/access-denied cases unless real backing state exists; diagnostics require adapter/port OPEN/UNBLOCKED state and may return `"unknown"` or `-ENOLINK`.
