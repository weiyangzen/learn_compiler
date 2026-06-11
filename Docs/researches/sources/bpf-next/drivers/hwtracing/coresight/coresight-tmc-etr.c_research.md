# Research: sources/bpf-next/drivers/hwtracing/coresight/coresight-tmc-etr.c

Source group: `group-001904-52fab8b140af`
Grouped report: `Docs/researches/groups/group-001904-52fab8b140af_research.md`

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-tmc-etr.c`
- Purpose: CoreSight TMC-ETR sink implementation. It allocates trace buffers in several backends (`flat`, in-hardware SG, CATU-backed, reserved memory), programs ETR hardware, exposes sysfs/perf sink ops, and handles crash/panic retention for reserved buffers.
- Important symbols: `struct etr_perf_buffer`, `struct etr_flat_buf`, `struct etr_sg_table`; SG table encoding macros (`ETR_SG_*`); buffer op tables (`etr_flat_buf_ops`, `etr_sg_buf_ops`, `etr_resrv_buf_ops`); mode selection in `tmc_alloc_etr_buf()`; exported helpers like `tmc_alloc_sg_table()`, `tmc_etr_get_buffer()`, `tmc_etr_set_catu_ops()`.
- Dependencies/integration: builds on `tmc_drvdata` and register helpers from `coresight-tmc.h`, CoreSight framework sink callbacks, perf AUX plumbing (`etm_perf_sink_config()`), DMA/IOMMU APIs, optional CATU discovery via `coresight_find_output_type()`, and crash metadata helpers.
- Risks/study notes: this file is concurrency-heavy (`spinlock`, `idr_mutex`, refcounts) and has many mode-specific fallbacks; read buffer ownership rules matter. SG address-to-offset translation and wrap handling are central to correctness. `tmc_panic_sync_etr()` exits via `CS_UNLOCK()` at the `out:` label after already unlocking, which is worth checking closely.
