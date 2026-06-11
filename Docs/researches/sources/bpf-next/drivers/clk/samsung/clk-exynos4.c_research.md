# Research: sources/bpf-next/drivers/clk/samsung/clk-exynos4.c

Source group: `group-001173-67bc924955f3`
Grouped report: `Docs/researches/groups/group-001173-67bc924955f3_research.md`

## `sources/bpf-next/drivers/clk/samsung/clk-exynos4.c`
Purpose: main Common Clock Framework driver for Exynos4210/4212/4412 top-level CMU. It defines the full clock tree with register offsets, parent-name groups, fixed/fixed-factor clocks, mux/divider/gate tables, PLL rate tables, CPU clock configs, and DT init hooks.

Important symbols/configuration:
- `enum exynos4_soc` and `enum exynos4_plls` drive SoC-specific registration paths.
- `exynos4_clk_regs`, `exynos4210_clk_save`, `exynos4x12_clk_save`, `src_mask_suspend*` define suspend/save policy.
- Large `PNAME(...)` sets encode parent topology; string names are the glue across mux/div/gate stages.
- `exynos4210_plls` and `exynos4x12_plls` select PLL implementations and optional 24 MHz rate tables.
- `e4210_armclk_d`, `e4212_armclk_d`, `e4412_armclk_d` feed `samsung_clk_register_cpu()` with CPU divider transitions.

Dependencies:
- Uses Samsung clock helpers from `clk.h` and CPU clock support from `clk-cpu.h`.
- Consumes DT clock IDs from `dt-bindings/clock/exynos4.h`.
- Uses OF helpers (`of_iomap`, `of_find_compatible_node`) and raw MMIO access.
- Depends on external fixed clocks matched by `ext_clk_match`.

Integration role:
- `exynos4_clk_init()` maps the CMU, registers external roots, synthesizes `fin_pll` from chipid `XOM[0]`, conditionally registers SoC-specific PLL/mux/div/gate/cpu clocks, installs suspend handlers, and exports the provider.
- `CLK_OF_DECLARE(...)` binds three compatibles to early boot init.
- `exynos4x12_core_down_clock()` programs idle downclock behavior for 4212/4412.

Risks:
- Clock topology is heavily string-coupled; a parent-name mismatch silently breaks downstream clocks.
- PLL rate tables are only attached for specific 24 MHz inputs; non-24 MHz boards rely on whatever default PLL behavior exists.
- `exynos4_get_xom()` falls back to 24 MHz `fin_pll` if lookup fails, which is safe-ish but can mask DT or chipid issues.
- Suspend/resume correctness depends on curated register lists; missing offsets would be hard to diagnose.

Study notes:
- Read `exynos4_clk_init()` first; it shows the registration order constraints.
- The SoC split is mostly data-driven: common CMU first, then `exynos4210` vs `exynos4x12` overlays.
- CPU clocks are not ordinary dividers here; they use dedicated transition tables and alternate parents.
