# Research: sources/bpf-next/drivers/clk/davinci/pll-da850.c

Source group: `group-001101-061f4724f938`
Grouped report: `Docs/researches/groups/group-001101-061f4724f938_research.md`

## `sources/bpf-next/drivers/clk/davinci/pll-da850.c`
Purpose: DA850/OMAP-L138/AM18xx-specific PLL topology description layered on the generic DaVinci PLL framework.

Important symbols/configuration: `da850_pll0_info`, `da850_pll1_info`, `SYSCLK(...)` descriptors for individual SYSCLKn outputs, OBSCLK parent tables, `da850_pll0_init()`, `da850_pll1_init()`, `of_da850_pll0_init()`, `of_da850_pll1_init()`. Registers clkdev aliases such as `"pll0_sysclk2"` for PSCs and async clocks, plus fixed-factor `"async2"`.

Dependencies: generic helpers from `pll.h` / `pll.c`, CFGCHIP syscon for unlock bits, OF mapping helpers, clkdev lookup layer.

Integration role: maps board-visible consumer names onto generic PLL outputs and sets DA850-specific defaults, especially PSC parent exposure and async clock relationships.

Risks: most registration return values are not checked, so partial clock tree construction is possible; `of_da850_pll0_init()` logs and returns on `of_iomap()` failure but does not surface an error code because it is early-init style. Parent defaults for `async3` assume `pll1_sysclk2` is preferable for CPU scaling isolation.

Study notes: this file is largely declarative. The real behavior lives in `pll.c`; this file defines names, valid outputs, and consumer bindings.
