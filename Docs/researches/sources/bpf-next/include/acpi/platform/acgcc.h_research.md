# Research: sources/bpf-next/include/acpi/platform/acgcc.h

Source group: `group-003711-a84ba9915183`
Grouped report: `Docs/researches/groups/group-003711-a84ba9915183_research.md`

## `sources/bpf-next/include/acpi/platform/acgcc.h`
- Purpose: GCC-specific ACPICA compiler adaptation layer.
- Important symbols: `ACPI_INLINE`, `ACPI_GET_FUNCTION_NAME`, `ACPI_PRINTF_LIKE`, `ACPI_UNUSED_VAR`, `COMPILER_VA_MACRO`, optional `ACPI_FALLTHROUGH`, GCC-specific `ACPI_FLEX_ARRAY`, and `ACPI_NONSTRING`.
- Dependencies/integration: selected by `acenv.h` for `__GNUC__`; in kernel builds it uses `<linux/stdarg.h>`, otherwise standard `<stdarg.h>`.
- Risks/study notes: several ACPICA diagnostics/safety annotations depend on these macros existing, so changing them affects warning coverage and structure layout tricks. The flexible-array union workaround is especially relevant for headers like `actbl2.h`.
