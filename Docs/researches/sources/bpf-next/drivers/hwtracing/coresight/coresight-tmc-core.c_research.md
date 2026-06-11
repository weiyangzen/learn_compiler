# Research: sources/bpf-next/drivers/hwtracing/coresight/coresight-tmc-core.c

Source group: `group-001903-037b207e257e`
Grouped report: `Docs/researches/groups/group-001903-037b207e257e_research.md`

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-tmc-core.c`
- Purpose: common Trace Memory Controller driver core covering ETB/ETF/ETR probe, miscdevice readout, crashdata exposure, capability discovery, and shared hardware helpers.
- Important symbols: shared hardware helpers (`tmc_wait_for_tmcready`, `tmc_flush_and_stop`, `tmc_enable_hw`, `tmc_disable_hw`, `tmc_get_memwidth_mask`), miscdevice file ops for live trace and crash trace, crashdata validation/preparation helpers, attribute groups for common TMC sysfs control, ETR capability setup (`tmc_etr_setup_caps`), reserved-memory discovery, and the central probe/remove paths `__tmc_probe()` / `__tmc_remove()`.
- Dependencies: `coresight-tmc.h` for type-specific helpers and register definitions, CoreSight registration/claim/sysfs helpers, miscdevice/file APIs, DMA/IOMMU support, OF reserved memory, ACPI, runtime PM/clocks, and crash-metadata helpers defined elsewhere.
- Integration role: decodes `CORESIGHT_DEVID` to determine ETB/ETF/ETR mode, installs the correct CoreSight ops table, registers `/dev` interfaces for trace retrieval, and optionally exposes reserved crash trace if metadata checks pass.
- Risks: crashdata integrity depends on metadata CRCs and address consistency; `__tmc_probe()` continues into crashdata handling even after some earlier errors because the final block is outside the main success path; live-read prepare/unprepare behavior is delegated by `config_type`, so type-specific code must stay aligned.
- Study notes: this file is mostly type-agnostic infrastructure. Actual capture/read programming for ETB/ETF/ETR is intentionally split into companion files.
