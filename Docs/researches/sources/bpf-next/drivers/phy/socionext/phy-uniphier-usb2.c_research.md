# Research: sources/bpf-next/drivers/phy/socionext/phy-uniphier-usb2.c

Source group: `group-002989-022cc0e37fa7`
Grouped report: `Docs/researches/groups/group-002989-022cc0e37fa7_research.md`

## `sources/bpf-next/drivers/phy/socionext/phy-uniphier-usb2.c`
- Purpose: simple UniPhier USB2 PHY driver that configures per-port syscon registers and optional VBUS.
- Important symbols: `uniphier_u2phy_soc_data` holds two register writes per port; `uniphier_u2phy_init()` writes them; `uniphier_u2phy_xlate()` walks a linked list of child PHY nodes to match `args->np`.
- Dependencies/config: parent node must resolve to a syscon regmap; child nodes need `reg` indexes selecting entries in the SoC data table; optional `"vbus"` regulator.
- Integration role: one provider node can expose multiple child PHYs with per-port settings.
- Risks/study notes: `dev_set_drvdata(dev, priv)` stores only the last allocated node, but the `next` chain links back through all earlier nodes, so translation works by reverse traversal. Optional regulator is fetched from the parent device for each child, not child-specific.
