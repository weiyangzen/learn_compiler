# Research: sources/bpf-next/drivers/acpi/riscv/Makefile

Source group: `group-001035-a7bb044cdb0c`
Grouped report: `Docs/researches/groups/group-001035-a7bb044cdb0c_research.md`

## `sources/bpf-next/drivers/acpi/riscv/Makefile`
- Purpose: build manifest for RISC-V ACPI support objects.
- Important configuration: always builds `rhct.o init.o irq.o`; conditionally builds `cpuidle.o` under `CONFIG_ACPI_PROCESSOR_IDLE`, `cppc.o` under `CONFIG_ACPI_CPPC_LIB`, and `rimt.o` under `CONFIG_ACPI_RIMT`.
- Integration role: shows the RISC-V ACPI split between baseline table/IRQ support and optional processor idle/CPPC/IOMMU features.
- Study notes: `cpuidle.o` hooks into generic processor-idle weak symbols, while `cppc.o` hooks into generic CPPC FFH helpers.
