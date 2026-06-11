# Research: sources/bpf-next/drivers/clk/davinci/pll.c

Source group: `group-001101-061f4724f938`
Grouped report: `Docs/researches/groups/group-001101-061f4724f938_research.md`

## `sources/bpf-next/drivers/clk/davinci/pll.c`
Purpose: generic DaVinci PLL framework implementing PLL core clocks, optional pre/post dividers, SYSCLKn outputs, AUXCLK, OBSCLK, notifier-driven reconfiguration sequencing, DT provider setup, and a platform driver.

Important symbols/configuration: register offsets/constants (`PLLCTL`, `PLLM`, `POSTDIV`, etc.), `davinci_pll_clk`, `davinci_pllen_clk`, `davinci_pll_clk_register()`, `davinci_pll_sysclk_register()`, `davinci_pll_obsclk_register()`, `of_davinci_pll_init()`, notifier callbacks `davinci_pllen_rate_change()` and `davinci_pll_sysclk_rate_change()`, `CLK_OF_DECLARE(da850_pll0, ...)`, `postcore_initcall(davinci_pll_driver_init)`.

Dependencies: common clock framework composite/divider/gate/mux APIs, syscon regmap, OF child-provider model, platform bus, optional `CONFIG_DEBUG_FS`.

Integration role: shared engine used by SoC descriptor files to materialize complete PLL trees and publish them to both DT and legacy consumers. It also enforces hardware sequencing around bypass/reset/GOSET during rate changes.

Risks: notifier blocks are global statics, so per-clock state is recovered indirectly from the clock being notified; registration paths allocate helper structs with plain `kzalloc` and do not show matching unregister/free paths in normal success cases; many OF provider allocations are never reclaimed because they are boot-time lifetime objects. Warning-only behavior on missing CFGCHIP may leave unlock-protected hardware partially unsupported.

Study notes: the core abstraction is `OSCIN > [PREDIV] > PLL > [POSTDIV] > PLLEN`, with SYSCLKn/OBSCLK/AUXCLK branching off. The rate-change notifiers are the most hardware-specific part.
