# Research: sources/bpf-next/drivers/net/ethernet/microchip/lan865x/Kconfig

Source group: `group-002590-92e8128f9fcf`
Grouped report: `Docs/researches/groups/group-002590-92e8128f9fcf_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/lan865x/Kconfig`
- Purpose and symbols: introduces `CONFIG_LAN865X` as a tristate SPI driver option for LAN8650/1 10BASE-T1S MACPHY parts; it `select`s `OA_TC6` and builds module `lan865x`.
- Integration, risks, study notes: build dependency is minimal and clearly ties the driver to the OPEN Alliance TC6 transport layer. No runtime logic here; the main study value is that the driver assumes SPI + OA-TC6 infrastructure is present.
