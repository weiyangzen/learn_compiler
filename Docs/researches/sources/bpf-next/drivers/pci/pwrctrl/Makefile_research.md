# Research: sources/bpf-next/drivers/pci/pwrctrl/Makefile

Source group: `group-002962-5ecf038d877d`
Grouped report: `Docs/researches/groups/group-002962-5ecf038d877d_research.md`

## `sources/bpf-next/drivers/pci/pwrctrl/Makefile`
- Purpose: maps Kconfig selections to objects for the PCI power-control subsystem.
- Important symbols/configuration: `pci-pwrctrl-core.o` is always built when `CONFIG_PCI_PWRCTRL=y/m`; `pci-pwrctrl-pwrseq.o`, `pci-pwrctrl-generic.o`, and `pci-pwrctrl-tc9563.o` are optional leaf modules.
- Dependencies: object naming mirrors Kconfig entries exactly; `pci-pwrctrl-generic.o` is composed from `generic.o`, and the core wrapper from `core.o`.
- Integration role: establishes the build split between reusable power-control core logic and individual drivers.
- Risks: none visible in logic; correctness depends on Kconfig symbol relationships staying aligned with these object rules.
- Study notes: the directory is intentionally modular: common notifier/DT orchestration in `core.o`, device-specific power sequencing in separate drivers.
