# Research: sources/bpf-next/arch/mips/alchemy/common/clock.c

Source group: `group-000766-8441918d3488`
Grouped report: `Docs/researches/groups/group-000766-8441918d3488_research.md`

## `sources/bpf-next/arch/mips/alchemy/common/clock.c`
Implements the Alchemy clock tree using the Linux common clk framework. It registers the root crystal clock, CPU clock, AUX PLLs, sysbus/peripheral/memory/LRCLK fixed-factor clocks, six frequency generators, and six internal-source mux/div clocks, with CPU-family-specific behavior.

Important symbols are the various `alchemy_clk_setup_*` helpers, `alchemy_auxpll_clk`, `alchemy_fgcs_clk`, divider tables, parent-name tables, and `alchemy_clk_aliases`. Dependencies are SoC sysreg accessors like `alchemy_rdsys()`/`alchemy_wrsys()`, clock framework APIs, and CPU type detection. Risks: a lot of register programming is CPU-model specific, disabled-state handling is encoded in parent mux values, and rate determination tries to balance active and inactive parents with heuristic selection.
