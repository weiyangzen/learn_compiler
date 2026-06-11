# Research: sources/bpf-next/drivers/acpi/acpica/utnonansi.c

Source group: `group-001029-540ac749b7ac`
Grouped report: `Docs/researches/groups/group-001029-540ac749b7ac_research.md`

## `sources/bpf-next/drivers/acpi/acpica/utnonansi.c`
Purpose: compatibility layer for non-ANSI or “safe” string helpers used across ACPICA tooling/debug builds.

Important symbols/configuration: always-built `acpi_ut_strlwr`, `acpi_ut_strupr`, `acpi_ut_stricmp`; debug/application-gated safe functions `acpi_ut_safe_strcpy`, `acpi_ut_safe_strcat`, `acpi_ut_safe_strncat`, and `acpi_ut_safe_strncpy`.

Dependencies/integration: uses libc-style `tolower`, `toupper`, `strlen`, `strcpy`, `strcat`, `strncat`, and kernel `strscpy_pad`. `acpi_ut_safe_strncpy` is consumed by debug allocation tracking in `uttrack.c`.

Risks: “safe” helpers only preflight lengths; they assume non-NULL `dest`/`source`. `acpi_ut_safe_strncat` computes `actual_transfer_length` correctly for overflow checks but passes raw `max_transfer_length` to `strncat`, so behavior still depends on the source being at least that long.

Study notes: these helpers are more relevant to ACPICA tools/debug paths than core runtime, which mostly precomputes exact buffer sizes.
