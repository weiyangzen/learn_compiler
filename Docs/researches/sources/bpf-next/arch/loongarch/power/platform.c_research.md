# Research: sources/bpf-next/arch/loongarch/power/platform.c

Source group: `group-000751-960c5461c459`
Grouped report: `Docs/researches/groups/group-000751-960c5461c459_research.md`

## `sources/bpf-next/arch/loongarch/power/platform.c`
- Purpose: platform-level wake configuration, cpufreq device registration, and ACPI S3 suspend-address discovery.
- Important symbols: `enable_gpe_wakeup()`, `enable_pci_wakeup()`, `loongson_cpufreq_init()`, `default_suspend_addr()`, and `loongson3_acpi_suspend_init()`.
- Dependencies/integration: uses ACPI bit registers/FADT, Loongson system config, and a simple platform device for cpufreq.
- Risks: ACPI reduced-hardware mode short-circuits wake register access; suspend entry address may come either from firmware `\SADR` or a default ACPI sleep-state call path.
- Study notes: `loongson_sysconf.suspend_addr` is later consumed by suspend asm/C code.
