# Research: sources/bpf-next/drivers/clk/clk-cs2000-cp.c

Source group: `group-001095-5a76986eeaf4`
Grouped report: `Docs/researches/groups/group-001095-5a76986eeaf4_research.md`

## `sources/bpf-next/drivers/clk/clk-cs2000-cp.c`
- Purpose: Cirrus Logic CS2000 fractional-N clock synthesizer driver exposing a single programmable output clock derived from `clk_in` or `ref_clk`.
- Important symbols/config: `struct cs2000_priv` keeps two input clocks, regmap, mode flags (`dynamic_mode`, `lf_ratio`, `clk_skip`), and suspend/resume state; key helpers convert between output rate and chip ratio registers (`cs2000_rate_to_ratio()`, `cs2000_ratio_to_rate()`), select ratio mode, freeze/unfreeze configuration, and wait for PLL lock.
- Dependencies/integration/risk/study notes: integrates with OF properties (`cirrus,dynamic-mode`, `cirrus,aux-output-source`, `cirrus,clock-skip`), regmap/I2C, PM resume, and `of_clk_hw_simple_get`. Risks include only channel 0 being implemented despite multi-channel register layout, static-mode dependence on preloading a 1:1 ratio, and parent selection semantics where `get_parent()` reflects mode rather than a hardware mux.
