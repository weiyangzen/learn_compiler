# Research: sources/bpf-next/arch/arm/kernel/psci_smp.c

Source group: `group-000695-db9b3eb7c4b0`
Grouped report: `Docs/researches/groups/group-000695-db9b3eb7c4b0_research.md`

## `sources/bpf-next/arch/arm/kernel/psci_smp.c`
- Purpose: PSCI-backed SMP and CPU hotplug operations for ARM.
- Important symbols/config: `psci_boot_secondary()`, `psci_cpu_disable()`, `psci_cpu_die()`, `psci_cpu_kill()`, `psci_smp_available()`, exported `psci_smp_ops`.
- Dependencies: `psci_ops`, logical-to-hardware CPU mapping, optional XIP address fixup, PSCI affinity/state constants.
- Integration role: provides `smp_operations` implementation selected by `setup.c` when firmware exposes PSCI.
- Risks: hotplug kill polling is best-effort and may warn after retries; Trusted OS residency blocks `CPU_OFF`; `cpu_on` absence makes SMP unavailable.
- Study notes: secondary boot entry address is either `virt_to_idmap(&secondary_startup)` or an XIP-adjusted physical address.
