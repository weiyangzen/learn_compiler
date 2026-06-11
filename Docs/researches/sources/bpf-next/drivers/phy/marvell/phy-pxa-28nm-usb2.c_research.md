# Research: sources/bpf-next/drivers/phy/marvell/phy-pxa-28nm-usb2.c

Source group: `group-002977-01ca585269d8`
Grouped report: `Docs/researches/groups/group-002977-01ca585269d8_research.md`

## `sources/bpf-next/drivers/phy/marvell/phy-pxa-28nm-usb2.c`
- Purpose: PXA1928 28 nm USB2 PHY driver with init-time PLL/TX/RX/OTG programming and power state control via VBUS-valid override bits.
- Important symbols: `mv_usb2_phy_28nm_init()` performs the whole analog setup and waits for PLL/impedance/SQ calibration; `mv_usb2_phy_28nm_power_on()` sets `PHY_28NM_CTRL3_*VALID`; `.exit` powers down PLL/analog/OTG and disables the clock.
- Dependencies/integration: generic PHY lifecycle, one clock, MMIO resource, OF compatible `"marvell,pxa1928-usb-phy"`.
- Risks: `mv_usb2_phy_28nm_power_off()` appears wrong: it writes `readl(...) | ~(flags)`, which sets unrelated bits instead of clearing the intended validity flags; mixed `readl/writel` vs `readw/writew` access widths in `.exit` deserve hardware-spec confirmation.
- Study notes: calibration waits are centralized and all failures drop the clock before returning.
