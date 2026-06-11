# Research: sources/bpf-next/drivers/clk/meson/clk-pll.h

Source group: `group-001113-ee3d73e50486`
Grouped report: `Docs/researches/groups/group-001113-ee3d73e50486_research.md`

## `sources/bpf-next/drivers/clk/meson/clk-pll.h`
- Purpose: defines the descriptor schema for the generic PLL engine.
- Important symbols/config: `struct pll_params_table`, `struct pll_mult_range`, helper macro `PLL_PARAMS`, flags `CLK_MESON_PLL_ROUND_CLOSEST` and `CLK_MESON_PLL_NOINIT_ENABLED`, and `struct meson_clk_pll_data` with enable/m/n/frac/lock/reset/current-detect fields plus init table/range metadata.
- Dependencies: `parm.h`, `regmap.h`, and CCF types.
- Integration role: SoC-specific clock drivers describe each PLL instance with this struct and choose one of the exported ops from `clk-pll.c`.
- Risks: the descriptor supports many optional fields, so behavior depends heavily on which `parm`s are “applicable”; partial or incorrect descriptions can alter enable sequencing or rate math.
- Study notes: this header is the key reference when reading SoC PLL descriptors, since every `reg_off/shift/width` triplet maps directly into the generic engine.
