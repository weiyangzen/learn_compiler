# Research: sources/bpf-next/drivers/phy/socionext/Makefile

Source group: `group-002989-022cc0e37fa7`
Grouped report: `Docs/researches/groups/group-002989-022cc0e37fa7_research.md`

## `sources/bpf-next/drivers/phy/socionext/Makefile`
- Purpose: object wiring for UniPhier PHY drivers.
- Important symbols: `phy-uniphier-usb2.o`, `phy-uniphier-usb3hs.o`, `phy-uniphier-usb3ss.o`, `phy-uniphier-pcie.o`, `phy-uniphier-ahci.o`.
- Integration role: `CONFIG_PHY_UNIPHIER_USB3` builds both HS and SS halves, matching the split driver design.
- Risks/study notes: no composite object; each source is a standalone platform driver.
