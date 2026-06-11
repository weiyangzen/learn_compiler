# Research: sources/bpf-next/drivers/firmware/psci/Kconfig

Source group: `group-001297-659215880a9a`
Grouped report: `Docs/researches/groups/group-001297-659215880a9a_research.md`

## `sources/bpf-next/drivers/firmware/psci/Kconfig`
Purpose: PSCI firmware config and optional checker. `ARM_PSCI_FW` is a hidden bool, while `ARM_PSCI_CHECKER` depends on CPU hotplug and idle support and excludes torture tests. Integration role: allows startup self-checking of PSCI hotplug/suspend behavior. Study note: the checker is framed as a boot-time validation tool rather than a runtime facility.
