# Research: sources/bpf-next/arch/arm64/include/asm/acpi.h

Source group: `group-000726-90fa31c69e2e`
Grouped report: `Docs/researches/groups/group-000726-90fa31c69e2e_research.md`

## `sources/bpf-next/arch/arm64/include/asm/acpi.h`
- Purpose: Main arm64 ACPI interface header covering MADT validation, ACPI enable/disable plumbing, CPU mapping helpers, parking protocol hooks, APEI, and NUMA helpers.
- Important symbols/config: `BAD_MADT_GICC_ENTRY`, `arch_get_idle_state_flags`, `disable_acpi`, `enable_acpi`, `acpi_has_cpu_in_madt`, `acpi_get_enable_method`, plus many `#ifdef CONFIG_*` gated declarations. Dependencies include ACPI, PSCI, memblock, ptrace, and SMP platform headers. Risks/study notes: behavior varies sharply with config; many helpers collapse to stubs, so call sites must tolerate `-ENOSYS`/`false` in non-ACPI builds.
