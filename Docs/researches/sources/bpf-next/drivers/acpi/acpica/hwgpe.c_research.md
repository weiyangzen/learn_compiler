# Research: sources/bpf-next/drivers/acpi/acpica/hwgpe.c

Source group: `group-001024-cc18feaa9766`
Grouped report: `Docs/researches/groups/group-001024-cc18feaa9766_research.md`

## `sources/bpf-next/drivers/acpi/acpica/hwgpe.c`
- Purpose: low-level General Purpose Event register access, enable/disable/clear/status operations, and bulk runtime/wakeup GPE programming.
- Important symbols/config: gated by `!ACPI_REDUCED_HARDWARE`; core primitives are `acpi_hw_gpe_read`, `acpi_hw_gpe_write`, `acpi_hw_low_set_gpe`, `acpi_hw_clear_gpe`, and enable-mask management via `enable_for_run`, `enable_for_wake`, `mask_for_run`.
- Dependencies/integration: used by the ACPI event subsystem; relies on OS memory/port I/O and GPE list walkers (`acpi_ev_walk_gpe_list`, `acpi_ev_get_gpe_event_info`).
- Risks/study notes: runtime enable respects masks, but wake enable writes `enable_for_wake` directly. `acpi_hw_check_all_gpes` skips one selected GPE under a lock only while resolving its register/mask; the subsequent full walk is unlocked.
