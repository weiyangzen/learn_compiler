# Research: sources/bpf-next/drivers/phy/cadence/Makefile

Source group: `group-002974-715e234932e4`
Grouped report: `Docs/researches/groups/group-002974-715e234932e4_research.md`

## `sources/bpf-next/drivers/phy/cadence/Makefile`
- Purpose: build mapping from Kconfig symbols to driver objects in this Cadence PHY directory.
- Important symbols/configuration: `obj-$(CONFIG_PHY_CADENCE_TORRENT) += phy-cadence-torrent.o`, `obj-$(CONFIG_PHY_CADENCE_DPHY) += cdns-dphy.o`, `obj-$(CONFIG_PHY_CADENCE_DPHY_RX) += cdns-dphy-rx.o`, `obj-$(CONFIG_PHY_CADENCE_SIERRA) += phy-cadence-sierra.o`, `obj-$(CONFIG_PHY_CADENCE_SALVO) += phy-cadence-salvo.o`.
- Dependencies: purely kernel build-system integration; the real dependency semantics live in `Kconfig`.
- Integration role: establishes module/object names that userspace tooling and kernel packaging will see.
- Risks: none in logic, but object naming matters for module names and symbol ownership; D-PHY Rx and Tx are separate objects with separate config flags.
- Study notes: useful mainly for confirming which source file implements which config option.
