# Research: sources/bpf-next/drivers/phy/hisilicon/phy-histb-combphy.c

Source group: `group-002976-125cfcf1bc43`
Grouped report: `Docs/researches/groups/group-002976-125cfcf1bc43_research.md`

## `sources/bpf-next/drivers/phy/hisilicon/phy-histb-combphy.c`
- Purpose: HiSilicon STB combo PHY supporting SATA, PCIe, or USB3 by programming a mode-select syscon and a small set of nano-PHY vendor registers.
- Important symbols/configuration: `struct histb_combphy_priv`, `struct histb_combphy_mode`, `histb_combphy_set_mode()`, `nano_register_write()`, `histb_combphy_xlate()`. DT may either fix the mode (`hisilicon,fixed-mode`) or describe selectable bits (`hisilicon,mode-select-bits`).
- Dependencies/integration: Uses MMIO plus parent syscon regmap, reference clock, POR reset, generic PHY, and phandle args carrying `PHY_TYPE_*`.
- Risks/study notes: Selectable and fixed-mode DT properties are mutually exclusive and enforced. The mode is stored in shared driver state during xlate, so multiple consumers requesting different modes would conflict by design.
