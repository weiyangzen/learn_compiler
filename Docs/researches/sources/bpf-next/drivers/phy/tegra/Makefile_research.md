# Research: sources/bpf-next/drivers/phy/tegra/Makefile

Source group: `group-002989-022cc0e37fa7`
Grouped report: `Docs/researches/groups/group-002989-022cc0e37fa7_research.md`

## `sources/bpf-next/drivers/phy/tegra/Makefile`
- Purpose: build logic for Tegra PHY drivers.
- Important symbols: `phy-tegra-xusb.o` composite from `xusb.o` plus SoC-specific `xusb-tegra*.o`; standalone `phy-tegra194-p2u.o`.
- Integration role: maps architecture configs into the XUSB composite and P2U standalone module.
- Risks/study notes: XUSB source set changes with SoC arch config; P2U is simpler and SoC-selected at runtime by OF match.
