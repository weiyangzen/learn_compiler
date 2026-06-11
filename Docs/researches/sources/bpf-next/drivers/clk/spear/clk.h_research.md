# Research: sources/bpf-next/drivers/clk/spear/clk.h

Source group: `group-001182-d5d6afad7206`
Grouped report: `Docs/researches/groups/group-001182-d5d6afad7206_research.md`

## `sources/bpf-next/drivers/clk/spear/clk.h`
Purpose: common SPEAr clock-framework declarations for custom clock types and register helpers.

Important symbols/configuration: defines mask constants for auxiliary synths; declares rate-table structs (`aux_rate_tbl`, `frac_rate_tbl`, `gpt_rate_tbl`, `pll_rate_tbl`), per-clock instance structs (`clk_aux`, `clk_frac`, `clk_gpt`, `clk_vco`, `clk_pll`), and registration APIs; `clk_calc_rate` and `clk_round_rate_index()` support ordered-table selection.

Dependencies: Linux CCF, spinlock types, basic integer types.

Integration role: shared ABI between generic SPEAr clock helper implementations and SoC-specific clock-tree builders.

Risks/study notes: several structs expose raw MMIO pointers and mutable rate-table pointers, so the framework assumes the SoC files supply long-lived static data.
