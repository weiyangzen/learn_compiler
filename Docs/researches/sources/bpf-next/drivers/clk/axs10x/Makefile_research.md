# Research: sources/bpf-next/drivers/clk/axs10x/Makefile

Source group: `group-001093-5d887221454e`
Grouped report: `Docs/researches/groups/group-001093-5d887221454e_research.md`

## `sources/bpf-next/drivers/clk/axs10x/Makefile`
Purpose: unconditional Kbuild inclusion for the AXS10X PLL drivers in this directory. Important symbols/configuration: `obj-y += i2s_pll_clock.o` and `obj-y += pll_clock.o`. Dependencies/integration: both drivers are always built when this directory participates in the build. Risk/study notes: no config guard is visible here, so directory-level inclusion controls everything.
