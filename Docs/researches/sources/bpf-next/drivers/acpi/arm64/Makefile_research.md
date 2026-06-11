# Research: sources/bpf-next/drivers/acpi/arm64/Makefile

Source group: `group-001030-cec6f67874fc`
Grouped report: `Docs/researches/groups/group-001030-cec6f67874fc_research.md`

## `sources/bpf-next/drivers/acpi/arm64/Makefile`
- Purpose: build manifest for ARM64 ACPI support objects.
- Important symbols/configuration: conditional objects `agdi.o`, `apmt.o`, `ffh.o`, `gtdt.o`, `iort.o`, `mpam.o`, `cpuidle.o`, `amba.o`; unconditional `dma.o`, `init.o`, `thermal_cpufreq.o`.
- Dependencies: Kconfig symbols such as `CONFIG_ACPI_AGDI`, `CONFIG_ACPI_FFH`, `CONFIG_ARM_AMBA`.
- Integration role: shows which subsystems are optional vs always built into the ARM64 ACPI codepath.
- Risks: none in isolation, but this file defines which features can exist at runtime even if init functions are conditionally called elsewhere.
- Study notes: `init.o` is unconditional and dispatches selected feature initializers; `thermal_cpufreq.o` is always built.
