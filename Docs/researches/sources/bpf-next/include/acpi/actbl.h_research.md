# Research: sources/bpf-next/include/acpi/actbl.h

Source group: `group-003710-1837573422a2`
Grouped report: `Docs/researches/groups/group-003710-1837573422a2_research.md`

## `sources/bpf-next/include/acpi/actbl.h`
- Purpose: foundational ACPI table definitions directly consumed by ACPICA, covering headers and core tables like RSDP/RSDT/XSDT/FACS/FADT.
- Important symbols: table signatures `ACPI_SIG_*`; packed structs `acpi_table_header`, `acpi_generic_address`, `acpi_table_rsdp`, `acpi_table_facs`, `acpi_table_fadt`; many FADT/FACS flag masks; internal descriptor `struct acpi_table_desc`; FADT-size/version macros `ACPI_FADT_V1_SIZE`..`V6_SIZE`.
- Dependencies/integration: forms the basis for table parsing throughout ACPICA and then includes additional table families from `actbl1.h`, `actbl2.h`, and `actbl3.h`; `acpi_gbl_FADT` exposed in `acpixf.h` uses the struct defined here.
- Risks/study notes: byte packing and exact field order are ABI-critical; comments explicitly reject C bitfields for wire-format reasons; FADT compatibility is length-driven rather than revision-driven because firmware is known to lie about versioning.
