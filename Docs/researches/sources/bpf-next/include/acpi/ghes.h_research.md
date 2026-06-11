# Research: sources/bpf-next/include/acpi/ghes.h

Source group: `group-003711-a84ba9915183`
Grouped report: `Docs/researches/groups/group-003711-a84ba9915183_research.md`

## `sources/bpf-next/include/acpi/ghes.h`
- Purpose: GHES (Generic Hardware Error Source) runtime structures and helpers for parsing HEST error status data and managing notifier-based reporting.
- Important symbols: `struct ghes`, estatus cache/node structs, severity enum (`GHES_SEV_*`), vendor-record notifier registration APIs, estatus-pool helpers, and inline record walkers like `acpi_hest_get_payload()` plus `apei_estatus_for_each_section`.
- Dependencies/integration: builds on `apei.h`, `hed.h`, HEST table structs from ACPI headers, and kernel list/RCU/timer/device primitives. Features are gated by `CONFIG_ACPI_APEI_GHES` and `CONFIG_ACPI_APEI_SEA`.
- Risks/study notes: payload parsing is revision-sensitive (`revision >> 8`), and the walker macro assumes correct `data_length` bounds from firmware. This header is central to how raw firmware error records become iterable section streams for RAS consumers.
