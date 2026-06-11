# Research: sources/bpf-next/drivers/clk/meson/clk-dualdiv.c

Source group: `group-001113-ee3d73e50486`
Grouped report: `Docs/researches/groups/group-001113-ee3d73e50486_research.md`

## `sources/bpf-next/drivers/clk/meson/clk-dualdiv.c`
- Purpose: implements the Meson “dual divider” clock type used for accurate low-frequency outputs such as 32.768 KHz clocks by alternating between two divider/count pairs.
- Important symbols/config: `struct meson_clk_dualdiv_data` accessor, internal rate helper `__dualdiv_param_to_rate`, table search `__dualdiv_get_setting`, ops `meson_clk_dualdiv_ops` and read-only `meson_clk_dualdiv_ro_ops`.
- Dependencies: uses `clk_regmap`, `meson_parm_read/write`, and a settings table supplied by SoC drivers. Rate selection is table-driven rather than fully synthesized.
- Integration role: shared engine for RTC/CEC-style clocks; visible consumers in this prompt are `c3-peripherals.c` and `g12a-aoclk.c`.
- Risks: if no table is provided, rate determination falls back to current hardware state and `set_rate` returns `-EINVAL`. The best-match search uses absolute error against a precomputed table, so supported rates are limited to what the SoC author encoded.
- Study notes: hardware exposes `n1/n2/m1/m2/dual`; software translates that to either simple division or weighted alternation. The pattern is unusual enough to merit separate study from ordinary mux/div/gate clocks.
