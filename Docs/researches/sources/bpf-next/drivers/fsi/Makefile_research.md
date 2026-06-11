# Research: sources/bpf-next/drivers/fsi/Makefile

Source group: `group-001303-67543f173c6a`
Grouped report: `Docs/researches/groups/group-001303-67543f173c6a_research.md`

## `sources/bpf-next/drivers/fsi/Makefile`
- Purpose: object-to-Kconfig mapping for FSI core, masters, and clients.
- Important symbols/configuration: `fsi-core.o` is under `CONFIG_FSI`; each optional driver object follows its matching Kconfig symbol.
- Dependencies/integration: build inclusion is entirely symbol-driven; this file is the authoritative compilation inventory for the subset.
- Risks: none in logic, but it defines subsystem composition and therefore what probe paths can exist in a given kernel.
- Study notes: useful for quickly understanding that `fsi-core.o` is the required substrate and everything else layers on it.
