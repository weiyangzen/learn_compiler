# Research: sources/bpf-next/drivers/phy/samsung/phy-exynos4x12-usb2.c

Source group: `group-002988-0b575684d6ef`
Grouped report: `Docs/researches/groups/group-002988-0b575684d6ef_research.md`

## `sources/bpf-next/drivers/phy/samsung/phy-exynos4x12-usb2.c`
- Purpose: Exynos4x12/Exynos3250 USB2 PHY backend with mode-switch and shared-resource coordination.
- Important symbols: `exynos4x12_setup_clk()`, `exynos4x12_power_on()/off()`, `exynos3250_usb2_phy_config`, `exynos4x12_usb2_phy_config`.
- Configuration/register model: direct register programming for OTG/host/HSIC PHYs plus PMU isolation; uses per-instance `ext_cnt`/`int_cnt` counters from the shared driver to manage shared dependencies between device/host/HSIC blocks.
- Dependencies: shared Samsung USB2 framework, PMU/sysreg regmaps, MMIO.
- Integration role: more complex than Exynos4210 because host and HSIC PHYs implicitly require device/host blocks and optional device/host mode switching in sysreg.
- Risks: counter-based dependency management is subtle; the file documents hardware-vs-manual reset bit mismatches, so accidental cleanup based on TRM alone would likely break real hardware.
- Study notes: `exynos3250_usb2_phy_config` only exposes one PHY and enables `has_refclk_sel`, while the broader Exynos4x12 config exposes all four PHY roles.
