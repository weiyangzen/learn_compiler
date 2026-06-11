# Research: sources/bpf-next/drivers/phy/samsung/phy-exynos5250-usb2.c

Source group: `group-002988-0b575684d6ef`
Grouped report: `Docs/researches/groups/group-002988-0b575684d6ef_research.md`

## `sources/bpf-next/drivers/phy/samsung/phy-exynos5250-usb2.c`
- Purpose: Exynos5250/5420 USB2 PHY backend for the shared Samsung USB2 frontend.
- Important symbols: `exynos5250_rate_to_clk()`, `exynos5250_isol()`, `exynos5250_power_on()/off()`, config exports `exynos5250_usb2_phy_config` and `exynos5420_usb2_phy_config`.
- Configuration/register model: separate host, OTG, and HSIC control blocks; manipulates mode-switch sysreg, host/OTG reset/clock fields, EHCI burst settings, and HSIC refclk dividers.
- Dependencies: common Samsung USB2 driver/header, PMU/sysreg regmaps, MMIO.
- Integration role: supplies the SoC-specific callbacks for device/host/HSIC power control and distinguishes Exynos5250 vs Exynos5420 isolation offsets and exposed PHY count.
- Risks: many paths duplicate OTG setup between device and host cases; raw magic bits are used for OHCI configuration and HSIC clock divider selection without symbolic explanation.
- Study notes: Exynos5420 reuses the same backend logic but exposes only host + one HSIC PHY in its config table.
