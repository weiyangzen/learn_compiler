# Research: sources/bpf-next/drivers/acpi/acpica/evgpeutil.c

Source group: `group-001022-210ba777c43e`
Grouped report: `Docs/researches/groups/group-001022-210ba777c43e_research.md`

## `sources/bpf-next/drivers/acpi/acpica/evgpeutil.c`
- Purpose: utility routines for walking GPE lists, mapping GPE indices to devices, and creating/deleting GPE interrupt blocks and handler metadata.
- Important symbols: `acpi_ev_walk_gpe_list`, `acpi_ev_get_gpe_device`, `acpi_ev_get_gpe_xrupt_block`, `acpi_ev_delete_gpe_xrupt`, `acpi_ev_delete_gpe_handlers`.
- Dependencies: global GPE interrupt/block lists, GPE spinlock, OS interrupt handler install/remove APIs.
- Integration role: provides reusable list infrastructure used by initialization, teardown, and API paths that need to locate or iterate GPE topology independent of dispatch logic.
- Risks: `acpi_ev_get_gpe_xrupt_block` appends a new interrupt descriptor before installing a non-SCI OS interrupt handler; a later install failure leaves list mutation concerns to callers/cleanup paths. Handler deletion assumes no concurrent use and is intended for termination-time cleanup.
- Study notes: `acpi_ev_walk_gpe_list` runs the callback while holding `acpi_gbl_gpe_lock`, so callback behavior must be lock-safe or intentionally minimal.
