# Research: sources/bpf-next/drivers/acpi/acpi_lpat.c

Source group: `group-001018-965f294a31f0`
Grouped report: `Docs/researches/groups/group-001018-965f294a31f0_research.md`

## `sources/bpf-next/drivers/acpi/acpi_lpat.c`
- Purpose: parses the ACPI `LPAT` package into a conversion table and provides raw↔temperature interpolation helpers.
- Important symbols: exported `acpi_lpat_raw_to_temp()`, `acpi_lpat_temp_to_raw()`, `acpi_lpat_get_conversion_table()`, and `acpi_lpat_free_conversion_table()`.
- Dependencies/integration: depends on device AML method `LPAT` and the public `<acpi/acpi_lpat.h>` interface so other drivers can convert thermal sensor values.
- Risks/study notes: interpolation assumes well-formed monotonic segments but does not guard against zero deltas, so malformed tables can divide by zero. `raw_to_temp()` handles increasing or decreasing raw ranges; `temp_to_raw()` is stricter and only searches increasing temperature intervals.
