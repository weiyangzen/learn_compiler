# Research: sources/bpf-next/drivers/clk/rockchip/rst-rv1126b.c

Source group: `group-001170-978eda6c6c4d`
Grouped report: `Docs/researches/groups/group-001170-978eda6c6c4d_research.md`

## `sources/bpf-next/drivers/clk/rockchip/rst-rv1126b.c`
Purpose: RV1126B reset lookup table covering all CRU partitions used by the clock driver.

- Important symbols: per-domain offset macros (`TOPCRU_RESET_OFFSET`, `BUSCRU_RESET_OFFSET`, `PERICRU_RESET_OFFSET`, `CORECRU_RESET_OFFSET`, `PMUCRU_RESET_OFFSET`, `PMU1CRU_RESET_OFFSET`, `DDRCRU_RESET_OFFSET`, `SUBDDRCRU_RESET_OFFSET`, `VICRU_RESET_OFFSET`, `VEPUCRU_RESET_OFFSET`, `NPUCRU_RESET_OFFSET`, `VDOCRU_RESET_OFFSET`, `VCPCRU_RESET_OFFSET`), `rv1126b_register_offset[]`, and `rv1126b_rst_init()`.
- Dependencies: `dt-bindings/reset/rockchip,rv1126b-cru.h` and the generic soft-reset registration helper.
- Integration role: paired directly with `clk-rv1126b.c`; it exposes reset lines matching the same domain breakdown used by the RV1126B clock tree.
- Risks: the encoded offsets depend on the exact CRU base layout defined in `clk.h`; a mismatch between those base constants and the reset table would corrupt addressing globally. As elsewhere, designated-array holes would alias to entry 0.
- Study notes: the domain grouping mirrors the clock file almost exactly, which makes cross-referencing clock and reset ownership straightforward.
