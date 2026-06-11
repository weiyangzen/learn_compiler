# Research: sources/bpf-next/drivers/hwtracing/coresight/coresight-catu.c

Source group: `group-001901-0268a5f76424`
Grouped report: `Docs/researches/groups/group-001901-0268a5f76424_research.md`

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-catu.c`
- Purpose: CoreSight CATU helper driver. It builds CATU translation tables for TMC-ETR system-memory tracing, switches CATU between pass-through and translate modes, and registers AMBA/platform driver frontends plus ETR buffer ops.
- Important symbols: `struct catu_etr_buf` stores the CATU scatter-gather table and `sladdr`; CATU entry/table geometry is encoded by `CATU_PAGE_*`, `CATU_PTRS_*`, `CATU_LINK_*`, `CATU_VALID_ENTRY`; `CATU_DEFAULT_INADDR` fixes the ETR-visible input base at 1 MiB alignment.
- Key flow: `catu_get_table()` maps a buffer offset to the right CATU table page; `catu_populate_table()` fills entries and prev/next links as a circular list; `catu_alloc_etr_buf()` allocates table backing for an ETR buffer; `catu_enable_hw()` detects an attached sysmem sink, fetches its ETR buffer via `tmc_etr_get_buffer()`, and programs `SLADDR/INADDR/MODE/AXICTRL`.
- Dependencies/integration: tightly coupled to TMC ETR SG helpers (`tmc_alloc_sg_table`, `tmc_sg_table_*`, `tmc_etr_set_catu_ops`), CoreSight helper registration, claim/disclaim flow, runtime PM, AMBA/platform probing, and ACPI IDs.
- Risks/study notes: `catu_enable_hw()` claims the CATU before calling `tmc_etr_get_buffer()`, but if `tmc_etr_get_buffer()` fails it returns without an obvious `coresight_disclaim_device_unlocked()` cleanup in this file; `catu_disable()` decrements `csdev->refcnt` before testing zero, so misuse could underflow; the table population logic assumes 4 KiB CATU pages and valid SG layout from TMC helpers.
