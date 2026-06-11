# Research: sources/bpf-next/drivers/acpi/arm64/cpuidle.c

Source group: `group-001030-cec6f67874fc`
Grouped report: `Docs/researches/groups/group-001030-cec6f67874fc_research.md`

## `sources/bpf-next/drivers/acpi/arm64/cpuidle.c`
- Purpose: ARM64 ACPI FFH LPI validation and PSCI-backed entry helpers for CPU idle.
- Important symbols/configuration: `psci_acpi_cpu_init_idle()`, `acpi_processor_ffh_lpi_probe()`, `acpi_processor_ffh_lpi_enter()`, `ARM64_LPI_IS_RETENTION_STATE()`.
- Dependencies: ACPI processor/LPI data, PSCI operations and power-state validation, CPU PM idle entry macros.
- Integration role: validates that ACPI LPI states encode legal PSCI `power_state` values and provides the entry callback used by ACPI processor idle code.
- Risks: only lower 32 bits of the LPI address are accepted as PSCI state, per FFH spec; invalid platform tables cause probe failure rather than silent fallback.
- Study notes: `arch_flags == 0` is treated as retention and uses the retention-specific idle-entry macro.
