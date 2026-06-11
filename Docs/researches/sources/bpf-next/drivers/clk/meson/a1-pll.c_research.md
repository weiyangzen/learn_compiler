# Research: sources/bpf-next/drivers/clk/meson/a1-pll.c

Source group: `group-001112-00fdba09dfee`
Grouped report: `Docs/researches/groups/group-001112-00fdba09dfee_research.md`

## `sources/bpf-next/drivers/clk/meson/a1-pll.c`
- Purpose: Amlogic A1 PLL clock provider defining fixed PLL, HiFi PLL, and derived `fclk_div{2,3,5,7}` outputs.
- Important symbols: register offsets under the A1 analog control block; `a1_fixed_pll_dco`, `a1_fixed_pll`, `a1_hifi_pll`; initialization sequences `a1_hifi_pll_init_regs`; fixed-factor divider clocks and critical gated outputs like `a1_fclk_div2`, `a1_fclk_div3`, `a1_fclk_div5`.
- Dependencies: Meson PLL/regmap helpers and DT clock IDs from `amlogic,a1-pll-clkc.h`.
- Integration role: registered through generic `meson_clkc_mmio_probe`, providing parent sources used later by the A1 peripherals driver.
- Risks: critical flags encode firmware/bootloader dependencies rather than runtime ownership, so these clocks are intentionally kept on. PLL init values are hard-coded magic sequences; correctness depends entirely on matching the intended silicon block.
- Study notes: smaller and easier than `a1-peripherals.c`; it shows the typical Meson pattern of DCO clock + post-divider/gate + exported derived fixed factors.
