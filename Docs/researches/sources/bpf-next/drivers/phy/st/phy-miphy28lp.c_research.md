# Research: sources/bpf-next/drivers/phy/st/phy-miphy28lp.c

Source group: `group-002989-022cc0e37fa7`
Grouped report: `Docs/researches/groups/group-002989-022cc0e37fa7_research.md`

## `sources/bpf-next/drivers/phy/st/phy-miphy28lp.c`
- Purpose: large multi-protocol MiPHY28lp driver for STiH407 supporting SATA, PCIe, and USB3 child PHYs behind one provider.
- Important symbols: extensive register tables for PLL ratios and per-generation tuning; `miphy28lp_xlate()` selects protocol from phandle args and resolves per-child address regions; `miphy28lp_init_*()` programs glue syscfg and protocol-specific PHY/PIPE settings; shared `miphy_mutex` serializes init.
- Dependencies/config: requires a `st,syscfg` regmap, child resets `"miphy-sw-rst"`, child `reg-names` resources for protocol-specific MMIO regions (`"sata-up"`, `"pcie-up"`, `"usb3-up"`, `"pipew"`), plus DT booleans and values like `st,ssc-on`, `st,sata-gen`.
- Integration role: provider for multiple child PHY nodes and multiple protocols, translating DT phandle args directly into PHY type.
- Risks/study notes: heavy use of magic register values and banked writes means behavior is silicon-specific and hard to validate without docs. `PHY_TYPE_name[]` indexing assumes enum values from `<dt-bindings/phy/phy.h>` line up with `PHY_TYPE_SATA/PCIE/USB3`. Initialization paths mix setup and bring-up, so repeated `.init` calls deserve scrutiny.
