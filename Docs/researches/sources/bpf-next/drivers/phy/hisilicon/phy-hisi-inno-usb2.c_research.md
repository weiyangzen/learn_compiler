# Research: sources/bpf-next/drivers/phy/hisilicon/phy-hisi-inno-usb2.c

Source group: `group-002976-125cfcf1bc43`
Grouped report: `Docs/researches/groups/group-002976-125cfcf1bc43_research.md`

## `sources/bpf-next/drivers/phy/hisilicon/phy-hisi-inno-usb2.c`
- Purpose: Driver for HiSilicon INNO USB2 PHY blocks with up to two UTMI ports. It programs internal test-port registers, manages a shared POR reset/clock, and exposes one PHY per child node.
- Important symbols/configuration: `struct hisi_inno_phy_priv`, `struct hisi_inno_phy_port`, `hisi_inno_phy_write_reg()`, `hisi_inno_phy_setup()`, `hisi_inno_phy_init()/exit()`. Match data differentiates `PHY_TYPE_0` and `PHY_TYPE_1` bit layouts.
- Dependencies/integration: Needs one MMIO region, a reference clock, one shared POR reset, and per-child UTMI resets obtained from child nodes. Each created PHY is marked 8-bit wide with `phy_set_bus_width()`.
- Risks/study notes: Probe silently supports only the first two child ports and warns beyond that. Shared clock/POR are toggled per-PHY init/exit, so concurrent multi-port consumers could contend unless upper layers serialize use.
