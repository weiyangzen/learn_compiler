# Research: sources/bpf-next/drivers/net/ethernet/microchip/Makefile

Source group: `group-002588-0901da3d2caf`
Grouped report: `Docs/researches/groups/group-002588-0901da3d2caf_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/Makefile`
- **Purpose:** Build wiring for Microchip Ethernet drivers.
- **Important symbols/configuration:** `obj-$(CONFIG_ENC28J60)`, `obj-$(CONFIG_ENCX24J600)`, and `obj-$(CONFIG_LAN743X)` define top-level objects. `lan743x-objs` splits `lan743x.o` into `lan743x_main.o`, `lan743x_ethtool.o`, and `lan743x_ptp.o`.
- **Dependencies:** Tied directly to the Kconfig symbols from the sibling `Kconfig`. Also delegates to subdirectories `lan865x/`, `lan966x/`, `sparx5/`, `vcap/`, and `fdma/`.
- **Integration role:** Converts configuration symbols into object lists and subdirectory recursion, so it is the concrete link between menu options and compiled binaries.
- **Risks and study notes:** The ENCX24J600 driver is split across `encx24j600.o` and `encx24j600-regmap.o`, which signals a helper/library-style separation. This file is the quickest way to see driver composition boundaries before opening sources.
