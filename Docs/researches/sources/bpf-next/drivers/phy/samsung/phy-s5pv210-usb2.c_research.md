# Research: sources/bpf-next/drivers/phy/samsung/phy-s5pv210-usb2.c

Source group: `group-002988-0b575684d6ef`
Grouped report: `Docs/researches/groups/group-002988-0b575684d6ef_research.md`

## `sources/bpf-next/drivers/phy/samsung/phy-s5pv210-usb2.c`
- Purpose: S5PV210 USB2 backend for the shared Samsung USB2 driver.
- Important symbols: `s5pv210_rate_to_clk()`, `s5pv210_isol()`, `s5pv210_phy_pwr()`, `s5pv210_usb2_phy_config`.
- Configuration/register model: simple device/host split with PMU isolation bits and a small set of power/reset/clock registers.
- Dependencies: common Samsung USB2 framework, MMIO, PMU regmap.
- Integration role: provides the oldest/simplest Samsung USB2 implementation in this subset, exporting two PHYs only.
- Risks: no internal refcounting or dependency coordination; correctness relies on the common wrapper and consumers not conflicting device/host usage.
- Study notes: unlike later Exynos backends, there is no mode-switch sysreg or HSIC support.
