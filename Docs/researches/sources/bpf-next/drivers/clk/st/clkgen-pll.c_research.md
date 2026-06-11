# Research: sources/bpf-next/drivers/clk/st/clkgen-pll.c

Source group: `group-001184-0ab927903c09`
Grouped report: `Docs/researches/groups/group-001184-0ab927903c09_research.md`

## `sources/bpf-next/drivers/clk/st/clkgen-pll.c`
- Purpose: implements ST PLL clock blocks and their ODF outputs for several STiH variants, including programmable A9 PLLs.
- Important symbols/configuration: `struct clkgen_pll_data` describes each PLL register map; `clkgen_pll_register()` registers the PLL proper, `clkgen_odf_register()` builds composite ODF outputs; rate math is split between PLL3200 C32 and PLL4600 C28 helpers; `clkgen_c32_pll_setup()` is the DT assembly path.
- Dependencies/integration: uses `clkgen.h` access macros and `readl_relaxed_poll_timeout()` for lock wait; exports only `clkgen_a9_lock`, with all device hookup done by `CLK_OF_DECLARE()` compatibles.
- Risks/study notes: programming disables PLL, writes fields, then reenables, so any consumer without proper parent fallback can glitch; `clkgen_c32_pll_setup()` incorrectly `kfree(pll_name)` on error even though `pll_name` is owned by the registered clk name, which is suspicious in visible code; correctness hinges on analog limits encoded in the parameter search.
