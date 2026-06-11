# Research: sources/bpf-next/drivers/phy/samsung/phy-exynos4210-usb2.c

Source group: `group-002988-0b575684d6ef`
Grouped report: `Docs/researches/groups/group-002988-0b575684d6ef_research.md`

## `sources/bpf-next/drivers/phy/samsung/phy-exynos4210-usb2.c`
- Purpose: Exynos4210 backend for the shared Samsung USB2 PHY framework.
- Important symbols: `exynos4210_rate_to_clk()`, `exynos4210_isol()`, `exynos4210_phy_pwr()`, `exynos4210_usb2_phy_config`.
- Configuration/register model: direct MMIO control of PHY power/clock/reset registers plus PMU isolation bits; exposes four logical PHYs: device, host, hsic0, hsic1.
- Dependencies: shared header `phy-samsung-usb2.h`, generic PHY framework via the common driver, regmap for PMU isolation.
- Integration role: supplies SoC-specific power-on/off callbacks and refclk encoding to the common Samsung USB2 frontend.
- Risks: host path writes `UPHY1CON` with raw boolean `on`, which is concise but hides register semantics; no reference counting here, so higher-level coordination must come from the common driver.
- Study notes: power-on order is explicitly “power then de-isolate,” opposite of some other backends.
