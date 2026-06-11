# Research: sources/bpf-next/drivers/hwtracing/intel_th/acpi.c

Source group: `group-001904-52fab8b140af`
Grouped report: `Docs/researches/groups/group-001904-52fab8b140af_research.md`

## `sources/bpf-next/drivers/hwtracing/intel_th/acpi.c`
- Purpose: ACPI glue driver for Intel Trace Hub platform devices.
- Important symbols: static ACPI-specific `intel_th_drvdata` instances with `host_mode_only = 1`; ACPI match table for `INTC1000` and `INTC1001`; `intel_th_acpi_probe()` collecting MEM/IRQ resources and calling `intel_th_alloc()`.
- Dependencies/integration: depends on `intel_th.h` core allocation/free APIs and ACPI companion/device-ID matching; registers as a plain `platform_driver`.
- Risks/study notes: resource collection filters only IRQ/MEM resources into a bounded `resource[TH_MMIO_END]` array, so probe behavior depends on the core’s expected ordering and count. The driver is thin: all substantial behavior is delegated to `intel_th_alloc()` / `intel_th_free()`.
