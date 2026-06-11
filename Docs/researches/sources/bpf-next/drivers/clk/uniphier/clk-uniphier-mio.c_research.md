# Research: sources/bpf-next/drivers/clk/uniphier/clk-uniphier-mio.c

Source group: `group-001194-5f615f852d53`
Grouped report: `Docs/researches/groups/group-001194-5f615f852d53_research.md`

## `sources/bpf-next/drivers/clk/uniphier/clk-uniphier-mio.c`
Purpose: static UniPhier Media I/O clock descriptions, mostly SD-channel mux+gate combos and USB2/USB2 PHY gates. Important macros encode repeated patterns: fixed SD source factors (`sd-44m`, `sd-33m`, etc.), per-channel selector muxes with explicit mask/value tables, and output gates. Integration role: these arrays are match data consumed by `clk-uniphier-core.c` for MIO/SD compatible strings. Risks/study notes: SD selectors use nontrivial sparse encodings (`masks[]` and `vals[]`), so correctness depends entirely on these tables; many clocks have `idx = -1`, meaning they are internal parents only.
