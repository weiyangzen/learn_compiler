# Research: sources/bpf-next/drivers/clk/mediatek/clk-mtk.h

Source group: `group-001112-00fdba09dfee`
Grouped report: `Docs/researches/groups/group-001112-00fdba09dfee_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mtk.h`
- Purpose: public descriptor/header layer for MediaTek common clock drivers.
- Important symbols: `CLK_DUMMY` and `GATE_DUMMY`; table structs `mtk_fixed_clk`, `mtk_fixed_factor`, `mtk_composite`, `mtk_clk_divider`, `mtk_clk_desc`; convenience macros such as `FIXED_CLK`, `FACTOR`, `MUX_GATE`, `MUX_DIV_GATE`, `DIV_GATE`.
- Dependencies: Linux CCF core types, spinlocks, MMIO types, and MediaTek reset support via `reset.h`.
- Integration role: platform clock drivers declare static tables with these structs/macros, then pass them into the common probe path from `clk-mtk.c`.
- Risks: many macros encode sentinel values like `-1` for absent mux/gate/divider pieces; misuse silently changes composite behavior. `mtk_clk_desc` assumes callers supply matching counts, locks, and optional PM/reset hooks consistently.
- Study notes: this header defines the data model; the meaning of each field becomes concrete in `clk-mtk.c`, `clk-mux.c`, and SoC-specific table files.
