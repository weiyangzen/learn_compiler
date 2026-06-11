# Research: sources/bpf-next/drivers/clk/samsung/clk-s3c64xx.c

Source group: `group-001180-f97604a9f6d9`
Grouped report: `Docs/researches/groups/group-001180-f97604a9f6d9_research.md`

## `sources/bpf-next/drivers/clk/samsung/clk-s3c64xx.c`
Describes the full S3C6400/S3C6410 clock tree in data tables and wires it into Samsung’s common helpers. Key content is register offsets, parent-name arrays, large mux/div/gate/alias tables, three PLL declarations using `pll_6552`/`pll_6553`, suspend-save register lists, and `s3c64xx_clk_init()` which maps registers, registers clocks, installs sleep handling, and publishes the provider. Dependencies are `clk.h`, `clk-pll.h`, DT bindings, and Samsung registration helpers; the integration role is SoC-specific topology assembly rather than low-level rate math. Risks are mostly configuration drift: alias IDs must match binding enums, S3C6400 vs S3C6410 tables diverge in multiple places, and the final `pr_info()` reads rates from mux IDs rather than raw PLL outputs.
