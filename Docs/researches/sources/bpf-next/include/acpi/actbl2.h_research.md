# Research: sources/bpf-next/include/acpi/actbl2.h

Source group: `group-003711-a84ba9915183`
Grouped report: `Docs/researches/groups/group-003711-a84ba9915183_research.md`

## `sources/bpf-next/include/acpi/actbl2.h`
- Purpose: packed ABI definitions for a large set of secondary ACPI tables not directly consumed by core ACPICA, but needed by Linux drivers, firmware parsers, and AML disassembly. `#pragma pack(1)` and widespread flexible-array tails make this a binary layout contract, not ordinary C data modeling.
- Important symbols: table signatures (`ACPI_SIG_*`), top-level table structs (`acpi_table_aest`, `acpi_table_iort`, `acpi_table_madt`, `acpi_table_nfit`, etc.), and many per-table enums/bit masks that encode spec-defined node/subtable types and flags. It also includes helper macros like NFIT device-handle construction/extraction.
- Dependencies/integration: relies on common ACPICA types such as `struct acpi_table_header`, `struct acpi_subtable_header`, `struct acpi_generic_address`, fixed-width integers, and `ACPI_FLEX_ARRAY`; these layouts are consumed wherever kernel code walks firmware tables in memory.
- Risks/study notes: versioned/variable-length layouts dominate here, so code must branch on revision/type before casting; many fields are offsets into the containing blob rather than pointers; reserved bits/ranges are common and easy to mishandle. Study this as a catalog of wire formats grouped by spec domain: AEST/AGDI/APMT for Arm, IORT/IOVT/IVRS for IOMMU topology, MADT for interrupt topology, NFIT/NHLT/PCCT for subsystem-specific firmware data.
