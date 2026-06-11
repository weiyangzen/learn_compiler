# Research: sources/bpf-next/drivers/clk/stm32/clk-stm32-core.c

Source group: `group-001185-63425b557d1d`
Grouped report: `Docs/researches/groups/group-001185-63425b557d1d_research.md`

## `sources/bpf-next/drivers/clk/stm32/clk-stm32-core.c`
- Purpose: shared RCC clock framework for newer STM32 drivers. It initializes resets/clocks from `stm32_rcc_match_data`, exposes a onecell clock provider, and implements reusable `clk_ops` for mux, gate, divider, and composite clocks.
- Important symbols:
  - `stm32_rcc_init()` is the main entry point: `of_match_node()` lookup, then `stm32_rcc_reset_init()`, then `stm32_rcc_clock_init()`.
  - `stm32_rcc_clock_init()` allocates `clk_hw_onecell_data`, pre-fills missing slots with `ERR_PTR(-ENOENT)`, optionally skips secure clocks via `check_security`, then registers each `clock_config`.
  - Low-level helpers `stm32_mux_*`, `stm32_gate_*`, `stm32_divider_*` directly read/write RCC MMIO registers.
  - Exported ops tables: `clk_stm32_mux_ops`, `clk_stm32_gate_ops`, `clk_stm32_divider_ops`, `clk_stm32_composite_ops`.
  - Registration wrappers `clk_stm32_*_register()` bind predeclared clock objects to `base`, `lock`, and shared `clock_data`, then call `devm_clk_hw_register()`.
- Dependencies/configuration: depends on Linux common clock framework (`clk-provider` helpers like `divider_get_val`, `divider_determine_rate`, `clk_hw_reparent`), device tree matching, MMIO accessors, and reset support from `reset-stm32.h`. A single global spinlock `rlock` serializes register updates.
- Integration role: this is the reusable backend consumed by `clk-stm32mp13.c`, `clk-stm32mp21.c`, and `clk-stm32mp25.c`; those files mainly provide tables and static clock objects, while this file supplies behavior.
- Risks:
  - `stm32_gate_endisable()` uses software refcounts `gate_cpt[]`; wrong sharing metadata or missed paths can desynchronize software count vs hardware state.
  - Safe-mux logic only moves to position 0 (`MUX_SAFE_POSITION`) and assumes that slot is truly safe.
  - `clk_stm32_divider_set_rate()` and composite equivalent return `rate` when divider is absent; this is nonstandard but intentional “no-op”.
  - Multi-mux reparenting is manual and only triggered through `set_parent`; external hardware changes would not propagate.
- Study notes: the key design is “static topology in SoC file + generic runtime ops here.” Follow composite enable/disable paths carefully; they combine gating, safe mux parking, divider programming, and shared-parent synchronization.
