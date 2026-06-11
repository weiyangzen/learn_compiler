# Research: sources/bpf-next/drivers/clk/sophgo/clk-cv18xx-ip.c

Source group: `group-001181-e0c91de4402d`
Grouped report: `Docs/researches/groups/group-001181-e0c91de4402d_research.md`

## `sources/bpf-next/drivers/clk/sophgo/clk-cv18xx-ip.c`
Purpose: implementation of CV18xx non-PLL clock ops: gate, divider, bypass divider, mux, bypass mux, multi-mux CPU clocks, and audio fractional clocks.

Important symbols/configuration: `cv1800_clk_gate_ops`, `cv1800_clk_div_ops`, `cv1800_clk_bypass_div_ops`, `cv1800_clk_mux_ops`, `cv1800_clk_bypass_mux_ops`, `cv1800_clk_mmux_ops`, `cv1800_clk_audio_ops`; rate selection is centralized in `mux_helper_determine_rate()`; divider programming uses `DIV_SET_EN_DIV_FACTOR`; MMUX logic maps parents through `parent2sel` / `sel2parent`.

Dependencies/integration: consumes the common structs/macros from `clk-cv18xx-common.h` and serves all macro-instantiated objects in `clk-cv1800.c`.

Risks: several paths depend on bypass/selector bits reflecting live hardware state; `mmux_set_parent()` writes `index` directly into the mux field instead of an explicit selector mapping, so correctness depends on descriptor tables matching hardware encoding; audio rate programming reduces M/N by GCD but does no explicit bounds validation here.

Study notes: this is the behavioral core for most CV18xx clocks. The shared rate-selection helper is the main abstraction to understand.
