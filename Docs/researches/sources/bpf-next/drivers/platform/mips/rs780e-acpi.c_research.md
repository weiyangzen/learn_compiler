# Research: sources/bpf-next/drivers/platform/mips/rs780e-acpi.c

Source group: `group-003075-0a0b19d9d664`
Grouped report: `Docs/researches/groups/group-003075-0a0b19d9d664_research.md`

## `sources/bpf-next/drivers/platform/mips/rs780e-acpi.c`
- Purpose: Programs ACPI/SCI-related PM I/O routing for a Loongson RS780E southbridge-style device.
- Key symbols: indexed PM access helpers (`pm_iowrite`, `pm_ioread`, `pm2_*`), `acpi_registers_setup()`, `acpi_hw_clear_status()`.
- Dependencies: raw port I/O (`inb/outb/inw/outw/inl/outl`), OF/platform resources, requested I/O region from DT-compatible `"loongson,rs780e-acpi"`.
- Integration role: platform probe allocates the ACPI I/O window, sets decode bases/status routing, enables SCI generation, and configures GPM pins/events.
- Risks/study notes: setup is heavily magic-number based; no remove path or region release because the driver is built-in via `builtin_platform_driver`; correctness depends on board wiring matching the programmed GPM assumptions.
