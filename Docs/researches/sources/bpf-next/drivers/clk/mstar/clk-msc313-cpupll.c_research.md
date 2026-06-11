# Research: sources/bpf-next/drivers/clk/mstar/clk-msc313-cpupll.c

Source group: `group-001116-a1819175d503`
Grouped report: `Docs/researches/groups/group-001116-a1819175d503_research.md`

## `sources/bpf-next/drivers/clk/mstar/clk-msc313-cpupll.c`
- Purpose: reverse-engineered CPU PLL driver for MSC313, with writable rate changes through opaque LPF programming registers.
- Important symbols: register block around `REG_LPF_*`; 32-bit registers are accessed as paired 16-bit words; rate formula uses `MULTIPLIER = 16 * 524288`; `msc313_cpupll_setfreq()` writes LPF high, toggles, then waits for `REG_LPF_LOCK`.
- Dependencies/integration: DT compatible `"mstar,msc313-cpupll"`; parent clock is unnamed index 0; provides a single `clk_hw` through `devm_of_clk_add_hw_provider`.
- Risks/study notes: comments explicitly note undocumented hardware and inferred behavior; `determine_rate()` tries to avoid overshoot by decrementing the register value; there is no lower-bound enforcement despite comments saying locks fail below ~220 MHz.
