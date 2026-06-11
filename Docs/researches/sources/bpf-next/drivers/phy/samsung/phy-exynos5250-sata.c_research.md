# Research: sources/bpf-next/drivers/phy/samsung/phy-exynos5250-sata.c

Source group: `group-002988-0b575684d6ef`
Grouped report: `Docs/researches/groups/group-002988-0b575684d6ef_research.md`

## `sources/bpf-next/drivers/phy/samsung/phy-exynos5250-sata.c`
- Purpose: Exynos5250 SATA SerDes/PHY driver with an external I2C-tuned analog block.
- Important symbols: `struct exynos_sata_phy`, `exynos_sata_phy_init()`, `wait_for_reg_status()`, PMU control bit `EXYNOS5_SATAPHY_PMU_ENABLE`.
- Configuration/register model: powers PHY via PMU syscon, resets and tunes SATA MMIO registers, sends a fixed two-byte I2C command (`0x3a, 0x0b`), then polls PLL lock in `PHSATA_STATM`.
- Dependencies: generic PHY, syscon/regmap, platform MMIO, I2C client lookup by phandle, dedicated `sata_phyctrl` clock.
- Integration role: provides one SATA PHY object to the SATA host driver and performs full analog bring-up during `.init`.
- Risks: poll helper is busy-loop based on jiffies with no sleep; I2C tuning is opaque and fixed; probe takes a device reference to the I2C client and only drops it on some failure paths.
- Study notes: unlike most PHY drivers here, `power_on()`/`power_off()` only toggle PMU enable, while the real sequencing lives in `.init`.
