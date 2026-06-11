# Research: sources/bpf-next/drivers/phy/intel/phy-intel-keembay-emmc.c

Source group: `group-002976-125cfcf1bc43`
Grouped report: `Docs/researches/groups/group-002976-125cfcf1bc43_research.md`

## `sources/bpf-next/drivers/phy/intel/phy-intel-keembay-emmc.c`
- Purpose: Keem Bay eMMC PHY power-control driver. It configures analog power-up, calibration, DLL frequency selection based on the current eMMC clock, and DLL readiness polling.
- Important symbols/configuration: `struct keembay_emmc_phy`, `keembay_emmc_phy_power()`, `keembay_emmc_phy_power_on/off()`, `keembay_emmc_phy_init()/exit()`, `FREQSEL_*`. The optional `emmcclk` is acquired lazily during `.init`.
- Dependencies/integration: Uses MMIO-backed `regmap`, generic PHY, and a clock produced by the SDHCI side, explicitly to avoid circular probe dependencies.
- Risks/study notes: DLL lock timing is deliberately very tolerant due to observed long-tail hardware behavior. Unsupported/high clock rates only warn and fall back to a default freq selector, so validation is weak.
