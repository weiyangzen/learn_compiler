# Research: sources/bpf-next/drivers/acpi/riscv/Kconfig

Source group: `group-001035-a7bb044cdb0c`
Grouped report: `Docs/researches/groups/group-001035-a7bb044cdb0c_research.md`

## `sources/bpf-next/drivers/acpi/riscv/Kconfig`
- Purpose: declares the RISC-V-specific ACPI `CONFIG_ACPI_RIMT` symbol.
- Important configuration: `config ACPI_RIMT` is a bare `bool`, so visibility/selection is expected elsewhere.
- Integration role: gates compilation of the RIMT parser and related IOMMU mapping support.
- Study notes: this file is minimal; the actual build wiring appears in the matching `Makefile`.
