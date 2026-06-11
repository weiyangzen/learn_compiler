# Research: sources/bpf-next/drivers/acpi/acpica/hwtimer.c

Source group: `group-001025-d35f2e78bb87`
Grouped report: `Docs/researches/groups/group-001025-d35f2e78bb87_research.md`

## `sources/bpf-next/drivers/acpi/acpica/hwtimer.c`
- Purpose: exported ACPICA interface for PM timer resolution, current tick read, and elapsed-time calculation.
- Important symbols: `acpi_get_timer_resolution`, `acpi_get_timer`, `acpi_get_timer_duration`; exports all three with `ACPI_EXPORT_SYMBOL`.
- Important configuration: disabled entirely under `ACPI_REDUCED_HARDWARE`; timer presence comes from `acpi_gbl_FADT.xpm_timer_block.address`; width from `ACPI_FADT_32BIT_TIMER`.
- Dependencies: `acpi_hw_read` for GAS access; `acpi_ut_short_divide`; constants `ACPI_PM_TIMER_FREQUENCY`, `ACPI_USEC_PER_SEC`.
- Integration role: thin public API over FADT timer description, used by code needing stable firmware timer measurements.
- Risks: duration helper only handles one rollover; callers must keep intervals below about 4.6s for 24-bit or ~20 minutes for 32-bit timers; missing timer returns `AE_SUPPORT`.
- Study notes: `acpi_get_timer` truncates to 32 bits even though the underlying read is 64-bit; duration math is done in 64-bit to avoid overflow during multiply.
