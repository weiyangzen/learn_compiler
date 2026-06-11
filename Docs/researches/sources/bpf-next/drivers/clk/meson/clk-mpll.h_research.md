# Research: sources/bpf-next/drivers/clk/meson/clk-mpll.h

Source group: `group-001113-ee3d73e50486`
Grouped report: `Docs/researches/groups/group-001113-ee3d73e50486_research.md`

## `sources/bpf-next/drivers/clk/meson/clk-mpll.h`
- Purpose: declares MPLL descriptor data and feature flags.
- Important symbols/config: `struct meson_clk_mpll_data` includes `sdm`, `sdm_en`, `n2`, optional `ssen`, optional `misc`, init register list/count, and `flags`; flags are `CLK_MESON_MPLL_ROUND_CLOSEST` and `CLK_MESON_MPLL_SPREAD_SPECTRUM`.
- Dependencies: `parm.h`, `reg_sequence`, and CCF definitions.
- Integration role: SoC clock files instantiate one of these per MPLL channel and pair it with `meson_clk_mpll_ops`.
- Risks: wrong field descriptions would corrupt unrelated PLL control bits because the implementation writes several fields during init and rate changes.
- Study notes: this header is the declarative side of `clk-mpll.c`; it exposes exactly which control points the generic MPLL engine expects.
