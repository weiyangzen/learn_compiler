# Research: sources/bpf-next/drivers/clk/zynq/pll.c

Source group: `group-001196-e48083d682e5`
Grouped report: `Docs/researches/groups/group-001196-e48083d682e5_research.md`

## `sources/bpf-next/drivers/clk/zynq/pll.c`
- Purpose/integration: legacy Zynq PLL `clk_hw` provider using direct MMIO, registered via `clk_register_zynq_pll()`. It depends on the common clock framework, `linux/clk/zynq.h`, raw register access, and a shared `spinlock_t`.
- Key points/risks/study notes: `zynq_pll_determine_rate()` clamps `fbdiv` to `PLL_FBDIV_MIN..MAX` (13..66); `recalc_rate()` reads `PLLCTRL_FBDIV`; enable/disable manipulate `RESET` and `PWRDWN`. Main risk is `zynq_pll_enable()` busy-waiting on `pll_status` with no timeout while holding the spinlock, which can hang hard if lock never arrives.
