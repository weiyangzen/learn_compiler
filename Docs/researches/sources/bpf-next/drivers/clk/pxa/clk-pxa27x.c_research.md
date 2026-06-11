# Research: sources/bpf-next/drivers/clk/pxa/clk-pxa27x.c

Source group: `group-001117-91d504e8cff7`
Grouped report: `Docs/researches/groups/group-001117-91d504e8cff7_research.md`

## `sources/bpf-next/drivers/clk/pxa/clk-pxa27x.c`
- Purpose: PXA27x-specific clock tree and frequency-switch logic, extending PXA25x with more power modes, system bus, LCD base, and memory-source selection.
- Important symbols: `pxa27x_freqs[]`, `pxa27x_is_ppll_disabled()`, core/run/cpll/system_bus/memory/lcd_base getters and mux ops, `pxa27x_clocks[]`, `pxa27x_clocks_init()`.
- Dependencies: common PXA helpers, SMEMC, PXA headers, DT clock declaration, fixed-rate PPLL at 312 MHz.
- Integration role: constructs the family’s base clocks and CKEN peripherals, with parent/rate behavior derived from `CCCR`, `CCSR`, and runtime `CLKCFG` bits.
- Risks: same hardcoded DT `ioremap()` issue as PXA25x. Several clocks infer mode from multiple hardware bits (`CPDIS`, turbo, fastbus), so inconsistent register state could yield surprising parent/rate combinations.
- Study notes: unlike PXA25x, some clocks expose a 13 MHz fallback parent when oscillator-forced mode is active; `lcd_base` and `memory` are read-only mux+rate composites reflecting that policy.
