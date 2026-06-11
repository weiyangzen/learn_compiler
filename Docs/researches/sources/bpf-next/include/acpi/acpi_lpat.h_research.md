# Research: sources/bpf-next/include/acpi/acpi_lpat.h

Source group: `group-003710-1837573422a2`
Grouped report: `Docs/researches/groups/group-003710-1837573422a2_research.md`

## `sources/bpf-next/include/acpi/acpi_lpat.h`
- Purpose: API for LPAT conversion tables used to translate between raw sensor values and temperatures.
- Important symbols: `struct acpi_lpat`, `struct acpi_lpat_conversion_table`, and conversion helpers `acpi_lpat_raw_to_temp`, `acpi_lpat_temp_to_raw`, `acpi_lpat_get_conversion_table`, `acpi_lpat_free_conversion_table`.
- Dependencies/integration: consumers pass `acpi_handle` and receive a parsed conversion table; the real implementation only exists under `CONFIG_ACPI`, otherwise all helpers are trivial stubs.
- Risks/study notes: non-ACPI builds silently return `0` or `NULL`, so call sites must treat these as “feature unavailable,” not valid conversions; actual interpolation/parsing logic is not visible here.
