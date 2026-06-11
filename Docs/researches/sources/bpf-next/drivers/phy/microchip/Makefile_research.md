# Research: sources/bpf-next/drivers/phy/microchip/Makefile

Source group: `group-002978-c11dc3c4005e`
Grouped report: `Docs/researches/groups/group-002978-c11dc3c4005e_research.md`

## `sources/bpf-next/drivers/phy/microchip/Makefile`
Purpose: build wiring for the Microchip PHY directory.

Important symbols/configuration:
- `obj-$(CONFIG_PHY_SPARX5_SERDES) := sparx5_serdes.o`
- `obj-$(CONFIG_PHY_LAN966X_SERDES) := lan966x_serdes.o`

Dependencies:
- Purely tied to the Kconfig symbols above.

Integration role:
- Confirms the directory currently exposes exactly two build targets.

Risks:
- None beyond normal Kbuild symbol/file coupling.

Study notes:
- Handy for quickly identifying the primary implementation units in this subtree.
