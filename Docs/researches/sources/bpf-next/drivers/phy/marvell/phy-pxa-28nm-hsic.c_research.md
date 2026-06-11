# Research: sources/bpf-next/drivers/phy/marvell/phy-pxa-28nm-hsic.c

Source group: `group-002977-01ca585269d8`
Grouped report: `Docs/researches/groups/group-002977-01ca585269d8_research.md`

## `sources/bpf-next/drivers/phy/marvell/phy-pxa-28nm-hsic.c`
- Purpose: PXA1928 28 nm HSIC PHY with explicit init/power/exit sequencing.
- Important symbols: `wait_for_reg()` centralizes `readl_poll_timeout`; `mv_hsic_phy_init()` sets PLL dividers and powers the PLL; `mv_hsic_phy_power_on()` enables HSIC, waits for impedance calibration, then optionally waits for connect interrupt.
- Dependencies/integration: generic PHY `.init/.power_on/.power_off/.exit`, one clock, MMIO resource, OF compatible `"marvell,pxa1928-hsic-phy"`.
- Risks: connect interrupt wait can timeout even if the PHY is otherwise usable; power-off only clears HSIC enable and leaves PLL/clock shutdown to `.exit`; clock-enable return is ignored.
- Study notes: the driver distinguishes init-time PLL bring-up from power-on-time link readiness.
