# Research: sources/bpf-next/drivers/net/ethernet/Kconfig

Source group: `group-002380-da7b47af8ae8`
Grouped report: `Docs/researches/groups/group-002380-da7b47af8ae8_research.md`

## `sources/bpf-next/drivers/net/ethernet/Kconfig`
- Purpose: top-level Ethernet driver Kconfig menu controlling vendor submenus and a few standalone drivers.
- Important symbols/config: `menuconfig ETHERNET`, `config MDIO`, plus direct driver options like `CX_ECAT`, `JME`, `KORINA`, `LANTIQ_ETOP`, `LANTIQ_XRX200`, `FEALNX`, `ETHOC`, `OA_TC6`.
- Dependencies: mostly `NET`; individual entries add architecture, bus, CRC32, MII, PHYLIB, or COMPILE_TEST constraints.
- Integration role: sources vendor-specific sub-Kconfigs, including `drivers/net/ethernet/8390/Kconfig`, `actions/Kconfig`, and `adaptec/Kconfig`, so it is the configuration root for this subtree.
- Risks: none algorithmic; the main study point is understanding that build reachability is determined here before the Makefiles matter.
- Study notes: `MDIO` is defined at this level, which matters for drivers such as `owl-emac` that depend on PHY/MDIO support indirectly.
