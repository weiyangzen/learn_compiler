# Research: sources/bpf-next/drivers/clk/st/clkgen-fsyn.c

Source group: `group-001184-0ab927903c09`
Grouped report: `Docs/researches/groups/group-001184-0ab927903c09_research.md`

## `sources/bpf-next/drivers/clk/st/clkgen-fsyn.c`
- Purpose: supports ST quad-channel frequency synthesizers, exposing both the internal PLL/VCO and per-channel digital fsynth outputs.
- Important symbols/configuration: `struct clkgen_quadfs_data` describes register layout/polarities; `st_fs660c32_*` instances cover multiple SoC variants; `st_clk_register_quadfs_pll()` and `st_clk_register_quadfs_fsynth()` create the clocks; rate math lives in `clk_fs660c32_*` helpers and `quadfs_*` ops.
- Dependencies/integration: depends on `clkgen.h` field access macros and DT `CLK_OF_DECLARE()` init; each node registers a PLL clock named `"%pOFn.pll"` plus up to four output clocks from either static tables or `clock-output-names`.
- Risks/study notes: rate search is heuristic/brute-force over `sdiv/mdiv/pe`; enable paths assume cached parameters are restored after suspend or parent-off cases; lock/standby/reset polarity fields are variant-specific and easy to misdescribe.
