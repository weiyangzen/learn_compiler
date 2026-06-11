# Research: sources/bpf-next/drivers/clk/samsung/clk-cpu.h

Source group: `group-001171-1d66f7c1f4eb`
Grouped report: `Docs/researches/groups/group-001171-1d66f7c1f4eb_research.md`

## `sources/bpf-next/drivers/clk/samsung/clk-cpu.h`
- Purpose: small public header for Samsung CPU-clock support.
- Important symbols: `CLK_CPU_HAS_DIV1` marks layouts with a second divider register; `CLK_CPU_NEEDS_DEBUG_ALT_DIV` tells the transition code to also constrain debug/ATB clocks while the alternate parent is active.
- `enum exynos_cpuclk_layout` is the ABI between SoC clock descriptions and `clk-cpu.c`; current supported layouts are `CPUCLK_LAYOUT_E4210`, `CPUCLK_LAYOUT_E5433`, `CPUCLK_LAYOUT_E850_CL0`, and `CPUCLK_LAYOUT_E850_CL1`.
- `struct exynos_cpuclk_cfg_data` defines per-parent-rate divider programming triples: `prate` in KHz plus `div0` and `div1` register images.
- Integration role: SoC-specific clock files supply arrays of `exynos_cpuclk_cfg_data` and a layout enum; `clk-cpu.c` consumes them during notifier-driven frequency transitions.
- Risk/study note: the header documents no sentinel requirement, but the implementation scans config arrays until `prate == 0`. That termination contract is implicit rather than enforced by the type.
