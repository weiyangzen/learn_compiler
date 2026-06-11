# Research: sources/bpf-next/drivers/firmware/google/Kconfig

Source group: `group-001297-659215880a9a`
Grouped report: `Docs/researches/groups/group-001297-659215880a9a_research.md`

## `sources/bpf-next/drivers/firmware/google/Kconfig`
Purpose: configuration menu for Google firmware drivers. Important options are `GOOGLE_SMI`, `GOOGLE_COREBOOT_TABLE`, `GOOGLE_CBMEM`, `GOOGLE_MEMCONSOLE_*`, `GOOGLE_FRAMEBUFFER_COREBOOT`, and `GOOGLE_VPD`, with dependency gating on x86/ACPI/DMI or coreboot-table presence. Integration role: exposes the Google firmware subsystem as modular pieces around coreboot tables, sysfs exports, framebuffer, console log, and GSMI/EFI variable support. Study note: `GOOGLE_MEMCONSOLE` is an internal umbrella selected by either legacy or coreboot-specific frontends.
