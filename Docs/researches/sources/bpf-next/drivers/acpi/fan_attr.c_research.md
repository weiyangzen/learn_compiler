# Research: sources/bpf-next/drivers/acpi/fan_attr.c

Source group: `group-001032-fa1be9d0d688`
Grouped report: `Docs/researches/groups/group-001032-fa1be9d0d688_research.md`

## `sources/bpf-next/drivers/acpi/fan_attr.c`
- Purpose: creates sysfs files exposing fan runtime status and ACPI 4 performance state metadata.
- Important symbols/config: `show_state`, `show_fan_speed`, `show_fine_grain_control`; `acpi_fan_create_attributes()` / `acpi_fan_delete_attributes()`.
- Dependencies: `acpi_fan_get_fst()` from `fan_core.c`; `struct acpi_fan` layout from `fan.h`; sysfs helpers.
- Integration role: optional augmentation used by `fan_core.c` when `_FST` exists, exposing `fan_speed_rpm`, `fine_grain_control`, and per-state `stateN`.
- Risks: presentation logic hardcodes several firmware sentinel interpretations (`0xFFFFFFFF`, bounds like control > 100, trip point > 9). If firmware encodes values differently, output becomes misleading rather than failing.
- Study notes: creation order matters because unwind paths manually remove already-created sysfs files.
