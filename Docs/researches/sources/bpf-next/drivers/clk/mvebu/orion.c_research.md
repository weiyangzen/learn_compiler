# Research: sources/bpf-next/drivers/clk/mvebu/orion.c

Source group: `group-001117-91d504e8cff7`
Grouped report: `Docs/researches/groups/group-001117-91d504e8cff7_research.md`

## `sources/bpf-next/drivers/clk/mvebu/orion.c`
- Purpose: compact early-init clock support for several Orion SoCs (5181/5182/5281/6183), all exposing CPU, TCLK, and one derived `"ddrclk"` ratio.
- Important symbols: per-SoC SAR bit defines and triplets of `get_tclk_freq`, `get_cpu_freq`, `get_clk_ratio`, plus one `coreclk_soc_desc` and `CLK_OF_DECLARE()` per SoC.
- Dependencies: mvebu core clock setup helper, OF early clock declaration, MMIO SAR reads.
- Integration role: each compatible (`marvell,mv88f5181-core-clock`, etc.) installs a small core clock tree without separate gate or mux registration.
- Risks: unsupported SAR encodings silently return `0` rates; ratio functions ignore `id` because only one ratio exists, so interface correctness relies on `orion_coreclk_ratios` staying single-entry.
- Study notes: implementation is intentionally repetitive, with each SoC hardcoding its own valid SAR options rather than sharing tables.
