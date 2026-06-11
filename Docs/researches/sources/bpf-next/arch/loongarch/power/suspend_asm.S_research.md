# Research: sources/bpf-next/arch/loongarch/power/suspend_asm.S

Source group: `group-000751-960c5461c459`
Grouped report: `Docs/researches/groups/group-000751-960c5461c459_research.md`

## `sources/bpf-next/arch/loongarch/power/suspend_asm.S`
- Purpose: low-level Loongson suspend entry and wakeup path.
- Important symbols: `SETUP_SLEEP`, `SETUP_WAKEUP`, and `loongarch_suspend_enter` with inner `loongarch_wakeup_start`.
- Dependencies/integration: saves a broad GPR subset on stack, stores `acpi_saved_sp`, flushes caches, calls firmware sleep routine via `loongarch_suspend_addr`, then re-establishes DMW windows, virtual addressing, and saved stack on wake.
- Risks: wake path manually enables paging via `CRMD`; any mismatch with restored page-table state or DMW setup would strand execution very early.
- Study notes: this is firmware-facing transition code, so it is much more platform/boot-contract sensitive than ordinary kernel asm.
