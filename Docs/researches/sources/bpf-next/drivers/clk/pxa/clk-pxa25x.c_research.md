# Research: sources/bpf-next/drivers/clk/pxa/clk-pxa25x.c

Source group: `group-001117-91d504e8cff7`
Grouped report: `Docs/researches/groups/group-001117-91d504e8cff7_research.md`

## `sources/bpf-next/drivers/clk/pxa/clk-pxa25x.c`
- Purpose: PXA25x-specific base clocks, frequency tables, DT/non-DT init, and CKEN peripheral registrations.
- Important symbols: CCCR encoding helpers, multiplier tables `L_clk_mult`/`M_clk_mult`/`N2_clk_mult`, `pxa25x_freqs[]`, core/run/cpll/memory clock accessors, `pxa25x_clocks[]`, `pxa25x_clocks_init()`.
- Dependencies: common PXA helpers, SMEMC row count accessors, PXA CPU/clock headers, DT clock declaration.
- Integration role: builds core frequency clocks (`cpll`, `run`, `core`, `memory`), registers family-specific CKEN consumers, and provides legacy dummy clocks for non-CCF-aware users.
- Risks: DT init uses hardcoded `ioremap(0x41300000, 0x10)` rather than DT resource lookup. Frequency change support is limited to the predefined `pxa25x_freqs[]` set.
- Study notes: `pxa25x_get_clk_frequency_khz()` queries the registered clocks rather than re-deriving everything locally, so it doubles as a sanity probe of the CCF graph.
