# Research: sources/bpf-next/drivers/phy/samsung/phy-exynos-pcie.c

Source group: `group-002988-0b575684d6ef`
Grouped report: `Docs/researches/groups/group-002988-0b575684d6ef_research.md`

## `sources/bpf-next/drivers/phy/samsung/phy-exynos-pcie.c`
- Purpose: Exynos5433 PCIe PHY init/exit routine provider.
- Important symbols: `struct exynos_pcie_phy`, `exynos5433_pcie_phy_init()`, `exynos5433_pcie_phy_exit()`, many FSYS/PMU reset and refclk bits.
- Configuration/register model: mixes regmap-based PMU/FSYS sequencing with direct MMIO writes to PHY tuning registers via `exynos_pcie_phy_writel()`.
- Dependencies: generic PHY, syscon/regmap, MMIO resource mapping, DT phandles for PMU and FSYS sysregs.
- Integration role: supplies one PHY to the PCIe controller and performs fixed register programming for refclk, resets, jitter tuning, and bandgap/power settings.
- Risks: heavily magic-number based tuning sequence with no status polling; supports only `samsung,exynos5433-pcie-phy`.
- Study notes: registered as `builtin_platform_driver`, not a loadable module, matching early platform bring-up expectations.
