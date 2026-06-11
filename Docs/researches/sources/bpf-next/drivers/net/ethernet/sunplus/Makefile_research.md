# Research: sources/bpf-next/drivers/net/ethernet/sunplus/Makefile

Source group: `group-002662-d4a599285c78`
Grouped report: `Docs/researches/groups/group-002662-d4a599285c78_research.md`

## `sources/bpf-next/drivers/net/ethernet/sunplus/Makefile`
- Build recipe for the Sunplus Ethernet driver.
- Important symbols: `obj-$(CONFIG_SP7021_EMAC) += sp7021_emac.o` and the composite object list `spl2sw_driver.o spl2sw_int.o spl2sw_desc.o spl2sw_mac.o spl2sw_mdio.o spl2sw_phy.o`.
- Integration role: ties `CONFIG_SP7021_EMAC` from Kconfig to a multi-object linked module/built-in target.
- Study note: object split suggests separate concerns for core driver flow, interrupts, descriptor handling, MAC, MDIO, and PHY logic, but no behavior is visible here beyond composition.
- Risk: build linkage is all-or-nothing; missing any listed object or symbol mismatch will fail module linkage rather than Kconfig resolution.
