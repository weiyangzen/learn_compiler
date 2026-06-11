# Research: sources/bpf-next/drivers/virt/coco/guest/report.c

Source group: `group-003507-8592bf6147fe`
Grouped report: `Docs/researches/groups/group-003507-8592bf6147fe_research.md`

## `sources/bpf-next/drivers/virt/coco/guest/report.c`
- Purpose: generic configfs-based TSM attestation report framework with one active provider and per-item cached report generation.
- Important symbols: global `provider`, `tsm_rwsem`, `struct tsm_report_state`, configfs attributes for `privlevel`, `service_provider`, `service_guid`, `inblob`, `outblob`, etc., `tsm_report_register/unregister()`, `tsm_report_read()`.
- Dependencies/integration: providers implement `struct tsm_report_ops`; configfs exposes `/config/tsm/report/...`; generation caching is tracked with `write_generation` and `read_generation`.
- Risks: single-provider global means backends are mutually exclusive; writes are rejected when generation arithmetic would wrap without a read; cached blob lifetime and invalidation are manual; configfs item count is used to block registration conflicts and warn on unregister with live items.
- Study notes: the critical flow is “userspace writes report descriptor fields -> reads `outblob`/others -> slow path calls provider -> subsequent reads hit cache until a write bumps generation”.
