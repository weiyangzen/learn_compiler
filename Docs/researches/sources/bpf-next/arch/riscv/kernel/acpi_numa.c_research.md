# Research: sources/bpf-next/arch/riscv/kernel/acpi_numa.c

Source group: `group-000857-0bc2a9e097b5`
Grouped report: `Docs/researches/groups/group-000857-0bc2a9e097b5_research.md`

## `sources/bpf-next/arch/riscv/kernel/acpi_numa.c`
RISC-V ACPI NUMA SRAT parsing. It keeps an early CPU→node map, maps SRAT RINTC affinity entries to logical CPUs via `acpi_get_cpu_uid`, logs PXM→hartid→node mappings, and initializes node presence via `acpi_numa_rintc_affinity_init`. Integration role is ACPI-based NUMA topology setup; study point is that MADT CPU discovery and SRAT NUMA mapping are intentionally separate passes.
