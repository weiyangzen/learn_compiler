# Research: sources/bpf-next/drivers/clk/imx/clk-imx6sl.c

Source group: `group-001103-3f158d7378c1`
Grouped report: `Docs/researches/groups/group-001103-3f158d7378c1_research.md`

## `sources/bpf-next/drivers/clk/imx/clk-imx6sl.c`
- Purpose: clock initialization for i.MX6SL plus a WAIT-mode erratum workaround that temporarily lowers ARM speed to keep the ARM:IPG ratio within hardware limits.
- Important symbols/config: register/bit macros for `CCSR`, `CACRR`, `CDHIPR`, `PLL_ARM`; wait-mode constants like `ARM_WAIT_DIV_396M`; helper trio `imx6sl_get_arm_divider_for_wait()`, `imx6sl_enable_pll_arm()`, `imx6sl_set_wait_clk()`; standard `hws`/`clk_hw_data` setup in `imx6sl_clocks_init()`.
- Dependencies: OF/iomap, common clock framework, `clk/imx.h`, DT bindings `imx6sl-clock.h`, local IMX clock helpers including `imx_cscmr1_fixup` and MMDC handshake masking.
- Integration role: provides the onecell clock provider for 6SL and also exposes the low-power transition helper used to satisfy ERR005311 during WAIT entry/exit.
- Risks: the WAIT workaround uses busy-wait loops with no timeout; static saved state in `imx6sl_enable_pll_arm()` / `imx6sl_set_wait_clk()` assumes serialized use; correctness depends on exact live PLL/CCSR state when entering WAIT.
- Study notes: keep the power-management logic separate from the clock-tree registration when reading. Relative to `imx6q`, this file is structurally similar but has a smaller graph and a more explicit low-power hardware workaround.
