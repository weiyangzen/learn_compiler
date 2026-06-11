# Research: sources/bpf-next/drivers/thermal/intel/int340x_thermal/processor_thermal_device_pci.c

Source group: `group-003363-4472921e3793`
Grouped report: `Docs/researches/groups/group-003363-4472921e3793_research.md`

## `sources/bpf-next/drivers/thermal/intel/int340x_thermal/processor_thermal_device_pci.c`
- Purpose: PCI driver for newer processor thermal devices that combine legacy ACPI exposure with direct MMIO threshold sensing, MSI/shared IRQ handling, delayed notifications, and optional feature modules.
- Key symbols: `struct proc_thermal_pci`; MMIO register descriptor table; `proc_thermal_irq_handler()` multiplexes package-threshold, workload-hint, and power-floor interrupts; `sys_set_trip_temp()` maps desired trip temperature into a TJmax-relative hardware threshold; PCI ID table encodes per-platform `driver_data` feature masks.
- Dependencies/integration: depends on `proc_thermal_mmio_add()`, optional `proc_thermal_add()`, thermal zone registration for `"TCPU_PCI"`, IRQ/MSI plumbing, and feature helpers for workload/power-floor.
- Risks/study notes: delayed work intentionally rate-limits user notifications by disabling threshold interrupt for `notify_delay_ms`; `msi_irq` is global, not per-device; when `proc_thermal_add()` fails, MMIO-only mode continues with `no_legacy = 1`.
