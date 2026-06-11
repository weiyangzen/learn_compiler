# Research: sources/bpf-next/drivers/acpi/acpica/acapps.h

Source group: `group-001019-03bffc4238d0`
Grouped report: `Docs/researches/groups/group-001019-03bffc4238d0_research.md`

## `sources/bpf-next/drivers/acpi/acpica/acapps.h`
- Purpose: common application/tooling header for ACPICA userland-style utilities.
- Important symbols/config: branding/sign-on macros `ACPI_COMMON_SIGNON`, `ACPI_COMMON_HEADER`, `ACPI_COMMON_BUILD_TIME`; usage-print helpers; file suffix constants; getopt globals and file/table helper prototypes.
- Dependencies: standard headers only when `ACPI_USE_STANDARD_HEADERS`; ACPICA core types like `acpi_status`, `ACPI_FILE`, `struct acpi_table_header`, `struct acpi_new_table_desc`.
- Integration role: defines small front-end conventions shared by ACPICA tools such as disassemblers/table utilities, especially file loading, path splitting, and CLI option parsing.
- Risks: macro-heavy printing APIs assume stdio side effects; dual use in kernel-derived and application builds means header consumers must supply compatible types/macros.
- Study notes: this is not kernel-driver logic; it is scaffolding for ACPICA tools around table ingestion and filename generation.
