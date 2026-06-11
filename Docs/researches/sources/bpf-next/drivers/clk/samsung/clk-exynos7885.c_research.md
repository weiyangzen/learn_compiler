# Research: sources/bpf-next/drivers/clk/samsung/clk-exynos7885.c

Source group: `group-001175-91dbd196caa5`
Grouped report: `Docs/researches/groups/group-001175-91dbd196caa5_research.md`

## `sources/bpf-next/drivers/clk/samsung/clk-exynos7885.c`
- Purpose: Common Clock Framework support for Exynos7885, with an early-registered `TOP` and `PERI` plus platform-driven `CORE` and `FSYS`. The file defines shared PLL distribution and the minimal downstream clock trees needed by those domains.
- Important symbols/config: `CLKS_NR_*` constants are manually tied to “last clock ID + 1”, so they define the exported ID space size for each CMU. `top_cmu_info` defines two shared PLLs and distributes divided clocks to `CORE`, `PERI`, and `FSYS`. `peri_cmu_info` provides “user” muxes and direct IP gates. `core_cmu_info` models interconnect/GIC/TREX clocks, many marked critical. `fsys_cmu_info` adds a USB PLL with a one-entry `pll_usb_rate_table` and gates for MMC and USB3/USB2 PHY-related clocks.
- Dependencies: `linux/clk-provider.h`, OF/platform headers, `dt-bindings/clock/exynos7885.h`, `clk.h`, and `clk-exynos-arm64.h`. Registration uses `exynos_arm64_register_cmu()`.
- Integration role: `TOP` is explicitly registered early via `CLK_OF_DECLARE` because its outputs feed other early domains. `PERI` is also early-registered because the MCT timer depends on it. `CORE` and `FSYS` arrive later through the `exynos7885_cmu_driver` platform driver and consume `TOP`-exported clocks such as `dout_core_bus`, `dout_peri_bus`, and `dout_fsys_bus`.
- Risks: the `CLKS_NR_*` comments indicate manual bookkeeping; clock-ID additions can silently break array sizing. The parent tables for `mout_core_*_p` repeat `"dout_shared0_div3"` in both final slots, which is worth checking against hardware documentation when modifying rates. Early/late split registration means dependency ordering matters. Critical core clocks (`CCI`, `GIC`, `TREX`) must remain enabled or the SoC fabric can fail.
- Study notes: understand this file in dependency order: `TOP` first, then `PERI`, then `CORE`/`FSYS`. Compared with Exynos7870, this file is narrower and more explicit about boot ordering. The `clk_name` fields in `peri_cmu_info`, `core_cmu_info`, and `fsys_cmu_info` show which local clock is treated as the domain’s main bus/root clock.
