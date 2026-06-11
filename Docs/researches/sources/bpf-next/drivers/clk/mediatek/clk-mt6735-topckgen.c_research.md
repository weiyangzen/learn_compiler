# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt6735-topckgen.c

Source group: `group-001107-f3fda6fc1c92`
Grouped report: `Docs/researches/groups/group-001107-f3fda6fc1c92_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt6735-topckgen.c`
MT6735 top clock generator: defines fixed clocks for undocumented signals, factor clocks, many mux parent arrays, and `mtk_mux` entries using `MUX_CLR_SET_UPD` and `MUX_GATE_CLR_SET_UPD`. It is descriptor-driven through `mtk_clk_simple_probe()` and `clk-mux.h`; main risks/study notes are the intentionally “best effort” modeling of unknown clocks (`rate 0`/commented guesses) and parent names like `syspll4_d2_d8` that are not defined in the visible subset and should be checked against the broader tree.
