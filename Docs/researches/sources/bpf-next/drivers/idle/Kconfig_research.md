# Research: sources/bpf-next/drivers/idle/Kconfig

Source group: `group-001919-1e5c17198b28`
Grouped report: `Docs/researches/groups/group-001919-1e5c17198b28_research.md`

## `sources/bpf-next/drivers/idle/Kconfig`
- Purpose: Kconfig entry for the Intel cpuidle driver.
- Important configuration: `config INTEL_IDLE` is a `bool`, depends on `CPU_IDLE`, `X86`, and `CPU_SUP_INTEL`.
- Integration role: enables building `intel_idle` while allowing `acpi_idle` to coexist for unsupported CPUs.
- Study notes: this file is pure build/config metadata, unrelated to the I3C drivers except by repository proximity.
