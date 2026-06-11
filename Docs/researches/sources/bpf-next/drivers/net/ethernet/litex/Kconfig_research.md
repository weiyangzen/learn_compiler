# Research: sources/bpf-next/drivers/net/ethernet/litex/Kconfig

Source group: `group-002526-6b3da66588ae`
Grouped report: `Docs/researches/groups/group-002526-6b3da66588ae_research.md`

## `sources/bpf-next/drivers/net/ethernet/litex/Kconfig`
- Purpose: Kconfig entry point for LiteX Ethernet support.
- Important symbols/configuration:
  - `NET_VENDOR_LITEX`: vendor menu gate, defaults `y`.
  - `LITEX_LITEETH`: tristate driver option, depends on `OF && HAS_IOMEM`.
- Dependencies:
  - Device-tree based probing and MMIO access are required by configuration.
- Integration role:
  - Makes the LiteX LiteEth driver selectable in the vendor Ethernet menu.
- Risks:
  - No `select PHYLIB`; consistent with the visible LiteEth driver being MAC-buffer/IRQ based with no phylib integration.
- Study notes:
  - Small file; main value is build gating and dependency expectations.
