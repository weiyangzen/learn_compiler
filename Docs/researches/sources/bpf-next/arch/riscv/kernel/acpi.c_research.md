# Research: sources/bpf-next/arch/riscv/kernel/acpi.c

Source group: `group-000857-0bc2a9e097b5`
Grouped report: `Docs/researches/groups/group-000857-0bc2a9e097b5_research.md`

## `sources/bpf-next/arch/riscv/kernel/acpi.c`
RISC-V ACPI boot enablement and table mapping layer. It parses `acpi=` early params, sanity-checks FADT for ACPI 6.6+ and HW-reduced mode, chooses DT vs ACPI boot path, caches MADT RINTC entries, provides ACPI table map/unmap and `acpi_os_ioremap`, exports raw PCI config-space accessors, and resolves CPU UID from cached RINTC data. Dependencies include EFI, memblock, PCI, serial/earlycon, and MADT/SPCR/BGRT parsing; main risk is boot-path sensitivity around EFI memory attributes and the explicit refusal to map kernel-owned memory as ACPI I/O.
