# Research: sources/bpf-next/drivers/acpi/acpica/evgpe.c

Source group: `group-001022-210ba777c43e`
Grouped report: `Docs/researches/groups/group-001022-210ba777c43e_research.md`

## `sources/bpf-next/drivers/acpi/acpica/evgpe.c`
- Purpose: core General Purpose Event enable/mask/reference management plus runtime GPE detection and dispatch.
- Important symbols: `acpi_ev_update_gpe_enable_mask`, `acpi_ev_enable_gpe`, `acpi_ev_mask_gpe`, `acpi_ev_add/remove_gpe_reference`, `acpi_ev_get_gpe_event_info`, `acpi_ev_gpe_detect`, `acpi_ev_detect_gpe`, `acpi_ev_gpe_dispatch`, async helpers for executing methods and re-enabling GPEs.
- Dependencies: GPE register/block structures, namespace-attached device GPE blocks, hardware helpers (`acpi_hw_*`), OS async execution, and namespace evaluation for `_Lxx/_Exx` methods.
- Integration role: this is the main interrupt/runtime path for GPE delivery. It ties hardware status/enable bits to ACPICA dispatch types: raw handler, normal handler, method, or implicit notify.
- Risks: locking is intentionally dropped and reacquired around some dispatches to avoid holding `acpi_gbl_gpe_lock` across callbacks. `disable_for_dispatch` and trigger mode determine when a GPE is cleared and re-enabled; mishandling can cause lost events or storms. `acpi_ev_mask_gpe` uses bit tests against `mask_for_run` in a way that must match register-bit encoding exactly.
- Study notes: follow the state machine: detect active bit, disable GPE, clear immediately if edge-triggered, dispatch, then `acpi_ev_finish_gpe` clears level-triggered status and conditionally re-enables.
