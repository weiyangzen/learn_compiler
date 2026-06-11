# Research: sources/bpf-next/drivers/acpi/riscv/cpuidle.c

Source group: `group-001035-a7bb044cdb0c`
Grouped report: `Docs/researches/groups/group-001035-a7bb044cdb0c_research.md`

## `sources/bpf-next/drivers/acpi/riscv/cpuidle.c`
- Purpose: validates and enters RISC-V ACPI FFH LPI states using SBI HSM suspend states.
- Important symbols: `acpi_processor_ffh_lpi_probe()` validates every nonzero LPI entry, and `acpi_processor_ffh_lpi_enter()` dispatches to retention vs non-retention suspend entry macros based on `SBI_HSM_SUSP_NON_RET_BIT`.
- Dependencies: generic ACPI processor idle core, RISC-V cpuidle/suspend support, SBI HSM feature probing, and per-CPU `processors`.
- Integration role: supplies the RISC-V implementation of the weak FFH LPI hooks used by `processor_idle.c`.
- Risks: only FFH/SBI-encoded LPIs are accepted; any malformed address encoding or invalid SBI power-state value rejects the entire CPU’s LPI setup.
- Study notes: validation explicitly checks FFH type bits `[63:60]`, reserved bits `[59:32]`, and interprets the low 32 bits as the SBI suspend state.
