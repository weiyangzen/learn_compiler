# Research: sources/bpf-next/drivers/clk/meson/clk-dualdiv.h

Source group: `group-001113-ee3d73e50486`
Grouped report: `Docs/researches/groups/group-001113-ee3d73e50486_research.md`

## `sources/bpf-next/drivers/clk/meson/clk-dualdiv.h`
- Purpose: declares the parameter table and register description format for the dual-divider clock type.
- Important symbols/config: `struct meson_clk_dualdiv_param` stores `n1/n2/m1/m2/dual`; `struct meson_clk_dualdiv_data` stores five `parm` fields plus a pointer to a parameter table; exported ops declarations.
- Dependencies: depends on `parm.h` and CCF types.
- Integration role: SoC drivers populate this struct to describe RTC/CEC dual-divider hardware without embedding logic locally.
- Risks: the interface assumes prevalidated tables and no bounds checking beyond what the core implementation does.
- Study notes: the separation between register layout (`meson_clk_dualdiv_data`) and legal synthesized rates (`meson_clk_dualdiv_param[]`) is key to understanding how the engine works.
