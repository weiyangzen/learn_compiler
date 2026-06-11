# Research: sources/bpf-next/drivers/clk/mediatek/clk-gate.h

Source group: `group-001107-f3fda6fc1c92`
Grouped report: `Docs/researches/groups/group-001107-f3fda6fc1c92_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-gate.h`
Defines the gate metadata ABI: `struct mtk_gate_regs`, `struct mtk_gate`, exported ops, and the `GATE_MTK`/`GATE_MTK_FLAGS` construction macros used throughout SoC leaf drivers. This header is the central schema for register offsets, parent naming, shift positions, and per-clock flags; study note: most SoC files in this subset are almost pure data tables built from these macros.
