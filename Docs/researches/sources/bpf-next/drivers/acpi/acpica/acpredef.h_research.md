# Research: sources/bpf-next/drivers/acpi/acpica/acpredef.h

Source group: `group-001020-30c73c2c3035`
Grouped report: `Docs/researches/groups/group-001020-30c73c2c3035_research.md`

## `sources/bpf-next/drivers/acpi/acpica/acpredef.h`
- Purpose: declares ACPICA’s predefined-name metadata, especially argument/return contracts for ACPI reserved methods and package-return schemas.
- Important symbols: `enum acpi_return_package_types`, packed argument macros like `METHOD_1ARGS`..`METHOD_5ARGS`, `METHOD_GET_ARG_COUNT`, `METHOD_GET_NEXT_TYPE`, and `PACKAGE_INFO(...)` for embedding package-shape metadata adjacent to a method entry.
- Configuration/integration: when `ACPI_CREATE_PREDEFINED_TABLE` is set, this header emits `acpi_gbl_predefined_methods[]`; with `ACPI_CREATE_RESOURCE_TABLE && ACPI_APPLICATION`, it also emits `acpi_gbl_resource_names[]` and `acpi_gbl_scope_names[]`. Otherwise it provides `extern` declarations, so the header is both definition source and interface.
- Dependencies: relies on ACPICA types/macros such as `u16`, `ACPI_RTYPE_*`, `ACPI_TYPE_*`, and `union acpi_predefined_info`, so it feeds the evaluator, repair logic, compiler, and help/debug tooling.
- Risks/study notes: this file is specification-heavy and encoding-dense; method arguments are bit-packed into 16 bits, so type/order mistakes are easy. Comments explicitly document firmware quirks (`_PRT`, `_Sx_`, `_WAK`), which is useful context for why some entries deliberately accept broader-than-spec shapes.
