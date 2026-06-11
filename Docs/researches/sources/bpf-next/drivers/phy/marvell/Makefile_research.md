# Research: sources/bpf-next/drivers/phy/marvell/Makefile

Source group: `group-002976-125cfcf1bc43`
Grouped report: `Docs/researches/groups/group-002976-125cfcf1bc43_research.md`

## `sources/bpf-next/drivers/phy/marvell/Makefile`
- Purpose: Build glue for Marvell PHY drivers.
- Important symbols/configuration: Maps many Kconfig symbols to objects; for the visible sources, `phy-armada375-usb2.o` and `phy-armada38x-comphy.o` are relevant.
- Dependencies/integration: Confirms object naming and shows this directory houses multiple unrelated PHY families.
- Risks/study notes: Useful when searching for object/module names or determining whether a driver is split by protocol or shared-comphy family.
