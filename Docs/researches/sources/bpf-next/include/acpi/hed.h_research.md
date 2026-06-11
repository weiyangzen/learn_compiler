# Research: sources/bpf-next/include/acpi/hed.h

Source group: `group-003711-a84ba9915183`
Grouped report: `Docs/researches/groups/group-003711-a84ba9915183_research.md`

## `sources/bpf-next/include/acpi/hed.h`
- Purpose: notifier interface for ACPI Hardware Error Device events.
- Important symbols: `register_acpi_hed_notifier()` and `unregister_acpi_hed_notifier()`.
- Dependencies/integration: depends only on Linux notifier infrastructure; likely used by GHES/APEI-adjacent code to subscribe to HED-triggered signaling.
- Risks/study notes: this is a narrow API surface; the main concern is notifier lifetime and call context, which are not documented here and must be learned from implementations.
