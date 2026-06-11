# Research: sources/bpf-next/drivers/clk/berlin/bg2q.c

Source group: `group-001094-1135f0e3bc6f`
Grouped report: `Docs/researches/groups/group-001094-1135f0e3bc6f_research.md`

## `sources/bpf-next/drivers/clk/berlin/bg2q.c`
- Purpose: Berlin2Q/BG2Q global clock registration using the common Berlin PLL/divider helpers.
- Important symbols/configuration: `bg2q_pll_map`, `bg2q_divs`, `bg2q_gates`, separate `cpupll_base`, fixed-factor `cpu` and `twd` clocks, and `berlin2q_clock_setup()` via `CLK_OF_DECLARE`.
- Dependencies: `berlin2-div.h`, `berlin2-pll.h`, `common.h`, DT bindings from `<dt-bindings/clock/berlin2q.h>`.
- Integration role: similar to `bg2.c` but simpler: SYSPLL and CPU PLL only, no AVPLL implementation yet, then divider/gate registration and provider exposure.
- Risks: file explicitly contains TODOs for AVPLL support and reference clock bypass switches, so the modeled clock tree is incomplete. As in `bg2.c`, failure cleanup only unmaps MMIO.
- Study notes: compare against `bg2.c` to see which subsystems were carried over and which are unimplemented for BG2Q.
