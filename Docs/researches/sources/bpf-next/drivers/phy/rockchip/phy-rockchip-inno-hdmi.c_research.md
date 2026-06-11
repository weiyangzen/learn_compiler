# Research: sources/bpf-next/drivers/phy/rockchip/phy-rockchip-inno-hdmi.c

Source group: `group-002986-e5dc94e653f9`
Grouped report: `Docs/researches/groups/group-002986-e5dc94e653f9_research.md`

## `sources/bpf-next/drivers/phy/rockchip/phy-rockchip-inno-hdmi.c`
- Purpose: large HDMI 2.0 transmitter PHY driver for RK3228/RK3328 that combines PHY power sequencing, pre/post PLL programming, TMDS analog tuning tables, IRQ-based ESD recovery on RK3328, and a clock provider exposing the pixel clock.
- Important symbols/config: `struct inno_hdmi_phy` owns regmap/clocks/PHY/clock-provider state; `pre_pll_cfg_table[]`, `post_pll_cfg_table[]`, and per-SoC `phy_cfg` tables are the main hardware knowledge base. `inno_hdmi_phy_get_tmdsclk()` adjusts TMDS rate based on bus width. Per-SoC `clk_ops` implement PLL-backed clock behavior, while per-SoC `ops` handle power sequences.
- Dependencies/integration: depends on regmap MMIO, clocks (`sysclk`, `refpclk`, `refoclk`), nvmem `cpu-version` on RK3328, optional IRQ, generic PHY, and OF clock provider registration.
- Risks/study notes: correctness hinges on selecting exact table matches for `(pixclock, tmdsclock)`; unsupported combinations fail hard. The file mixes PHY and clock-provider roles, so consumer ordering matters. RK3328 IRQ handling force-cycles `PDATA_EN` after ESD-related interrupts, a hardware-specific recovery path worth remembering when debugging intermittent link drops.
