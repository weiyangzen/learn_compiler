# Research: sources/bpf-next/drivers/clk/rockchip/clk-mmc-phase.c

Source group: `group-001165-265a2ced814e`
Grouped report: `Docs/researches/groups/group-001165-265a2ced814e_research.md`

## `sources/bpf-next/drivers/clk/rockchip/clk-mmc-phase.c`
- Purpose: MMC sample/drive clock phase implementation for Rockchip hosts, with both coarse 90-degree steps and fine delay-element tuning, plus notifier-based phase restoration across parent-rate drops.
- Important symbols: `struct rockchip_mmc_clock`; phase math in `rockchip_mmc_get_phase()` / `rockchip_mmc_set_phase()`; notifier `rockchip_mmc_clk_rate_notify()`; registration API `rockchip_clk_register_mmc()`.
- Dependencies/config: CCF phase ops and notifiers, optional GRF-backed regmap writes, direct MMIO fallback, Rockchip-specific delay assumptions.
- Integration role: exposes tuning-sensitive MMC phase clocks so MMC drivers can select sampling points while remaining robust to later clock-rate changes.
- Risks: fine delay uses a fixed 60 ps assumption even though comment says hardware range is 44–77 ps, so computed degrees are approximate. `cached_phase` is not initialized in this file before notifier registration, making its first use dependent on allocator contents unless set elsewhere by caller behavior.
- Study notes: notifier only actively restores phase when the new rate is lower than the old rate; rate increases are intentionally ignored.
