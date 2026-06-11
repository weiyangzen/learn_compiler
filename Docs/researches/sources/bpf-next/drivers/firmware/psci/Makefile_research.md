# Research: sources/bpf-next/drivers/firmware/psci/Makefile

Source group: `group-001297-659215880a9a`
Grouped report: `Docs/researches/groups/group-001297-659215880a9a_research.md`

## `sources/bpf-next/drivers/firmware/psci/Makefile`
Build role: always builds `psci.o` when `CONFIG_ARM_PSCI_FW` is set and adds `psci_checker.o` for `CONFIG_ARM_PSCI_CHECKER`. Integration role: Kbuild split between the PSCI core and optional validation module.
