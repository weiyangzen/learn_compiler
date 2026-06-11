# Research: sources/bpf-next/drivers/acpi/acpica/utprint.c

Source group: `group-001029-540ac749b7ac`
Grouped report: `Docs/researches/groups/group-001029-540ac749b7ac_research.md`

## `sources/bpf-next/drivers/acpi/acpica/utprint.c`
Purpose: ACPICA-local `vsnprintf`/`snprintf`/`sprintf` implementation plus number scanning/printing helpers, mainly for environments where libc is not relied upon.

Important symbols/configuration: formatting flags `ACPI_FORMAT_*`; helpers `acpi_ut_bound_string_length`, `acpi_ut_bound_string_output`, `acpi_ut_put_number`, `acpi_ut_scan_number`, `acpi_ut_print_number`, `acpi_ut_format_number`; public formatting entry points `vsnprintf`, `snprintf`, `sprintf`, and application-only stdio wrappers `vprintf`/`printf`/`vfprintf`/`fprintf`.

Dependencies/integration: numeric conversion depends on `acpi_ut_divide` and `acpi_ut_short_multiply` from `utmath.c`; printable digit tables come from ACPICA globals. Application wrappers serialize output with `acpi_gbl_print_lock` and `acpi_gbl_print_buffer`.

Risks: formatting support is intentionally partial; unsupported qualifiers/specifiers fall back to literal output. Signed handling is subtle: some qualifier branches cast through narrower signed types in ways that deserve care when auditing formatting mismatches.

Study notes: return value follows normal `vsnprintf` style of total characters that would have been produced, while output is safely clipped by `end`. This is core infrastructure for ACPICA diagnostics and tools.
