# Research: sources/bpf-next/include/acpi/actbl3.h

Source group: `group-003711-a84ba9915183`
Grouped report: `Docs/researches/groups/group-003711-a84ba9915183_research.md`

## `sources/bpf-next/include/acpi/actbl3.h`
- Purpose: additional packed ACPI table definitions for platform configuration areas like SRAT/SLIT/TPM2/SPCR/VIOT/watchdog tables, again aimed at drivers and tooling rather than ACPICA core execution.
- Important symbols: table signatures (`ACPI_SIG_*`), top-level structs such as `acpi_table_spcr`, `acpi_table_srat`, `acpi_table_tpm2`, `acpi_table_viot`, `acpi_table_wdat`, plus enums/flags for SRAT affinity records, TPM2 start methods, VIOT node types, and watchdog actions/instructions.
- Dependencies/integration: same ACPICA base types as `actbl2.h`; these structs are the ABI bridge between raw firmware tables and kernel subsystems such as NUMA, console redirection, TPM, virtualization/IOMMU, and watchdog.
- Risks/study notes: many tables have revision-specific trailers or alternate interpretations under the same signature (`TCPA`, `TPM2`), so consumers must validate table revision and length before walking subtables. SRAT and VIOT are especially offset/count driven, which makes bounds checking the central correctness concern.
