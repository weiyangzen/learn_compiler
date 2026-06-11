# Research: sources/bpf-next/drivers/accel/qaic/qaic_ras.c

Source group: `group-001015-f05e5d6d1fde`
Grouped report: `Docs/researches/groups/group-001015-f05e5d6d1fde_research.md`

## `sources/bpf-next/drivers/accel/qaic/qaic_ras.c`
- Purpose: consumes QAIC RAS/status MHI messages, decodes device error syndromes, exposes aggregate error counters in sysfs, and escalates fatal faults.
- Important symbols/configuration: RAS header constants (`MAGIC`, `VERSION`, `HDR_SZ`), `enum err_type`/`enum err_source`, packed syndrome structs per source, counter sysfs attrs (`ce_count`, `ue_count`, `ue_nonfatal_count`), and MHI driver `qaic_ras_mhi_driver`.
- Dependencies: MHI `QAIC_STATUS` channel, PCI logging, sysfs group management, and `mhi_soc_reset()` for fatal UE handling.
- Integration role: asynchronous health/error reporting path separate from the control plane; increments persistent counters on `qdev` and can trigger device reset on uncorrectable errors.
- Risks: device-provided message lengths and source/type values are validated but still require exact wire compatibility; log output is verbose and source-specific; only one receive buffer is kept alive and must be requeued successfully.
