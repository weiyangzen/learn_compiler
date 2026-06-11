# Research: sources/bpf-next/drivers/acpi/riscv/rhct.c

Source group: `group-001035-a7bb044cdb0c`
Grouped report: `Docs/researches/groups/group-001035-a7bb044cdb0c_research.md`

## `sources/bpf-next/drivers/acpi/riscv/rhct.c`
- Purpose: parses the RISC-V RHCT table to expose per-hart ISA strings and cache-block-operation sizes.
- Important symbols: `acpi_get_riscv_isa()` locates the ISA string for a Linux CPU by first resolving its ACPI UID; `acpi_get_cbo_block_size()` walks all hart-info nodes and accumulates CBOM/CBOZ/CBOP sizes.
- Dependencies: RHCT table structures, `acpi_get_cpu_uid()`, and ACPI table mapping APIs.
- Integration role: runtime/boot-time helper for RISC-V ACPI consumers that need hart ISA metadata or cache block operation sizing.
- Risks: returned ISA pointers refer directly into the mapped RHCT table, so lifetime depends on that mapping staying valid; malformed node offsets are only partially defended against by table-end bounded iteration.
- Study notes: the code supports both early-boot callers passing an explicit table mapping and runtime callers using a cached mapping retained without `acpi_put_table()`.
