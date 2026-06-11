# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun20i-d1-r.c

Source group: `group-001186-079b6367ea0d`
Grouped report: `Docs/researches/groups/group-001186-079b6367ea0d_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun20i-d1-r.c`
PRCM/R-domain CCU driver for Allwinner D1/R528/T113. It defines a small clock tree rooted in `r_ahb` and `r_apb0`, peripheral gates for timer/TWD/PPU/IR/RTC/CPUCFG, a reset map, a `clk_hw_onecell_data` export table, and a standard `platform_driver` probe using `devm_sunxi_ccu_probe()`.

Important symbols are the `SUNXI_CCU_MP_DATA_WITH_MUX` root clocks, the gated bus clocks, `sun20i_d1_r_ccu_desc`, and the reset offsets that pair with the same register blocks. Dependencies are Linux clock-provider/platform APIs plus the sunxi CCU helper layers (`ccu_common.h`, `ccu_reset.h`, `ccu_gate.h`, `ccu_mp.h`) and dt-binding IDs from `ccu-sun20i-d1-r.h`. Risk is low-level register coupling: enable/reset bits share registers but occupy different bit positions, so descriptor mistakes would be hard to diagnose. Study note: this file is intentionally much smaller than the main D1 CCU because it only covers the always-on/PRCM island.
