# Research: sources/bpf-next/include/linux/soc/pxa/smemc.h

Source group: `group-003813-b8b924539ea2`
Grouped report: `Docs/researches/groups/group-003813-b8b924539ea2_research.md`

## `sources/bpf-next/include/linux/soc/pxa/smemc.h`
- Purpose: API for PXA static memory controller and legacy clock-frequency helpers.
- Important symbols: socket timing setters, SDRAM row/memclkdiv queries, `pxa_smemc_get_mdrefr()`, and legacy `pxa25x_get_clk_frequency_khz()` / `pxa27x_get_clk_frequency_khz()`.
- Dependencies/integration: memory-controller and PCMCIA platform code use these to tune timings and inspect controller state.
- Risks/study notes: comments explicitly mark some clock helpers as legacy stopgaps pending full clock-framework conversion.
