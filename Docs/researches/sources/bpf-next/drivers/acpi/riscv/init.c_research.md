# Research: sources/bpf-next/drivers/acpi/riscv/init.c

Source group: `group-001035-a7bb044cdb0c`
Grouped report: `Docs/researches/groups/group-001035-a7bb044cdb0c_research.md`

## `sources/bpf-next/drivers/acpi/riscv/init.c`
- Purpose: RISC-V ACPI architecture init hook.
- Important symbols: `acpi_arch_init()` initializes GSI mapping unconditionally and RIMT support conditionally with `IS_ENABLED(CONFIG_ACPI_RIMT)`.
- Dependencies: `riscv_acpi_init_gsi_mapping()` and `riscv_acpi_rimt_init()` from the local arch support.
- Integration role: central entry point that wires RISC-V-specific ACPI table/IRQ initialization into generic ACPI startup.
- Study notes: this file is a thin dispatcher; the substantive logic lives in `irq.c` and `rimt.c`.
