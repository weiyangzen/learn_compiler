# Research: sources/bpf-next/drivers/clk/ti/fapll.c

Source group: `group-001194-5f615f852d53`
Grouped report: `Docs/researches/groups/group-001194-5f615f852d53_research.md`

## `sources/bpf-next/drivers/clk/ti/fapll.c`
Purpose: DM816-style Flying Adder PLL driver, covering both the main PLL and multiple synthesizer outputs. Important structures are `fapll_data` for the parent PLL and `fapll_synth` for outputs; ops handle bypass-aware rate calculation, enable/disable, simple multiplier selection for the main PLL, and integer/fractional synthesizer programming via `freq` and `div` registers. Integration role: `ti_fapll_setup()` builds a onecell provider whose index 0 is the PLL and later indices are synthesizers, using `clock-output-names` and optional `clock-indices`. Dependencies are raw MMIO, common clock registration, and board-specific register layouts encoded by address heuristics like `fapll_is_ddr_pll()` and `is_audio_pll_clk1()`. Risks/study notes: several hardware assumptions are hard-coded by low 16-bit MMIO offsets; main PLL divider support is explicitly incomplete; `ti_fapll_wait_lock()` loops while the register value is nonzero, so all-zero reads short-circuit into timeout/error behavior.
