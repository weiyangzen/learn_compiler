# Research: sources/bpf-next/drivers/phy/rockchip/phy-rockchip-emmc.c

Source group: `group-002986-e5dc94e653f9`
Grouped report: `Docs/researches/groups/group-002986-e5dc94e653f9_research.md`

## `sources/bpf-next/drivers/phy/rockchip/phy-rockchip-emmc.c`
- Purpose: Rockchip eMMC PHY driver controlling DLL/pad calibration, drive impedance, output tap delay, and optional strobe pulldown through GRF.
- Important symbols/config: `struct rockchip_emmc_phy` carries GRF offset and DT-tunable fields (`drive-impedance-ohm`, `rockchip,enable-strobe-pulldown`, `rockchip,output-tapdelay-select`). `rockchip_emmc_phy_power()` encapsulates the DLL bring-up and polling on `CALDONE`/`DLLRDY`.
- Dependencies/integration: depends on parent GRF syscon, optional late-acquired `emmcclk`, and generic PHY lifecycle. Probe reads the child `reg` property as the per-instance GRF offset rather than an MMIO resource.
- Risks/study notes: the clock is intentionally acquired in `.init` to avoid circular probe dependencies with SDHCI. Rate-to-frequency-band selection warns for unsupported ranges but still proceeds. Polling timeouts are generous because lock time is PVT-sensitive, so failures here likely indicate either bad clocking or marginal silicon.
