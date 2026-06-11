# Research: sources/bpf-next/include/acpi/button.h

Source group: `group-003711-a84ba9915183`
Grouped report: `Docs/researches/groups/group-003711-a84ba9915183_research.md`

## `sources/bpf-next/include/acpi/button.h`
- Purpose: minimal header for ACPI button device IDs and lid-state query availability.
- Important symbols: HID strings for power/lid/sleep buttons and `acpi_lid_open()`.
- Dependencies/integration: functionality is conditional on `CONFIG_ACPI_BUTTON`; when absent, `acpi_lid_open()` is stubbed to return open.
- Risks/study notes: the fallback semantics are intentionally permissive, so callers must treat the stub as “feature unavailable, assume open” rather than a real hardware read.
