# Research: sources/bpf-next/drivers/nfc/nxp-nci/Makefile

Source group: `group-002925-5373b9bfea56`
Grouped report: `Docs/researches/groups/group-002925-5373b9bfea56_research.md`

## `sources/bpf-next/drivers/nfc/nxp-nci/Makefile`
- Purpose: object composition for the NXP NCI driver.
- Important symbols/config: `nxp-nci-objs = core.o firmware.o`, `nxp-nci_i2c-objs = i2c.o`.
- Dependencies: corresponding Kconfig symbols.
- Integration role: splits the stack into a reusable core plus a separate transport module.
- Risks: none beyond build wiring.
- Study notes: firmware download logic is part of the core module, not transport-specific.
