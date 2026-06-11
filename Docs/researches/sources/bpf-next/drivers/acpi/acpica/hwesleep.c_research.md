# Research: sources/bpf-next/drivers/acpi/acpica/hwesleep.c

Source group: `group-001024-cc18feaa9766`
Grouped report: `Docs/researches/groups/group-001024-cc18feaa9766_research.md`

## `sources/bpf-next/drivers/acpi/acpica/hwesleep.c`
- Purpose: executes extended sleep/wake flows via ACPI 5+ FADT sleep control/status GAS registers.
- Important symbols/config: `acpi_hw_execute_sleep_method` evaluates named control methods with one integer arg; `acpi_hw_extended_sleep` writes `ACPI_X_WAKE_STATUS`, programs `SLP_TYP`/`SLP_EN`, calls `acpi_os_enter_sleep`, and polls wake status.
- Dependencies/integration: driven by higher-level sleep-state entry code and FADT/global sleep-type state (`acpi_gbl_sleep_type_a`, `_SST`, `_WAK` methods).
- Risks/study notes: only `sleep_type_a` is used, per spec note in comments. Wake prep optionally reprograms S0 sleep type if `acpi_gbl_sleep_type_a_s0` is valid, so S0 support affects resume sequencing.
