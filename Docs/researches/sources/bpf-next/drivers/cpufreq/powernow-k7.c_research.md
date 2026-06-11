# Research: sources/bpf-next/drivers/cpufreq/powernow-k7.c

Source group: `group-001218-2d77b3d081d5`
Grouped report: `Docs/researches/groups/group-001218-2d77b3d081d5_research.md`

## `sources/bpf-next/drivers/cpufreq/powernow-k7.c`
- Purpose: AMD K7 PowerNow! driver supporting legacy BIOS PSB/PST tables and optional ACPI perf states. Important globals: `powernow_table`, `fsb`, `latency`, `minimum_speed`, `maximum_speed`, `have_a0`, plus `acpi_force`.
- Mechanisms: startup checks CPUID PowerNow capabilities (`check_powernow()`), derives FSB from `cpu_khz`, then tries BIOS parsing (`powernow_decode_bios()`) or ACPI (`powernow_acpi_init()`). State transitions split FID and VID from `driver_data`, apply errata workarounds for A0 stepping, and write `MSR_K7_FID_VID_CTL`.
- Risks/study notes: BIOS scanning directly walks physical memory for `"AMDK7PNOW!"`; correctness depends on firmware tables matching live CPUID/FSB/maxfid/startvid. Half-multiplier invalidation and ACPI correction logic are tightly coupled to documented errata and are worth tracing alongside `powernow-k7.h`.
