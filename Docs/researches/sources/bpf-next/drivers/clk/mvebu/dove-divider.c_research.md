# Research: sources/bpf-next/drivers/clk/mvebu/dove-divider.c

Source group: `group-001116-a1819175d503`
Grouped report: `Docs/researches/groups/group-001116-a1819175d503_research.md`

## `sources/bpf-next/drivers/clk/mvebu/dove-divider.c`
- Purpose: Dove-specific programmable divider driver for several PLL-derived clocks (`axi`, `gpu`, `vmeta`, `lcd`).
- Important symbols: `struct dove_clk`; hardware helper `dove_load_divider()` toggles a load bit and reset bit sequence; `axi_divider[]` is a non-linear divider decode table.
- Dependencies/integration: initialized from `dove_divider_clk_init()` and registered as a onecell provider; parents are rooted at a fixed-rate synthetic `"core-pll"` clock.
- Risks/study notes: raw register programming is device-specific and uses tight `ndelay(250)` timing; divider-table mode requires exact table matches, otherwise set-rate returns `-EINVAL`.
