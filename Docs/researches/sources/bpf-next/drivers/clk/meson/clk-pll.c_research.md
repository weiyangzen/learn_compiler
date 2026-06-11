# Research: sources/bpf-next/drivers/clk/meson/clk-pll.c

Source group: `group-001113-ee3d73e50486`
Grouped report: `Docs/researches/groups/group-001113-ee3d73e50486_research.md`

## `sources/bpf-next/drivers/clk/meson/clk-pll.c`
- Purpose: provides the main reusable Meson PLL implementation for multiplier/divider/fraction-based PLLs, including enable/disable, lock polling, rate determination, and special PCIe behavior.
- Important symbols/config: rate conversion helpers `__pll_params_to_rate`, `__pll_params_with_frac`; table/range search via `meson_clk_get_pll_settings`; lifecycle ops `meson_clk_pll_init`, `meson_clk_pll_enable`, `meson_clk_pll_disable`, `meson_clk_pll_set_rate`; exported ops `meson_clk_pll_ops`, `_ro_ops`, and `meson_clk_pcie_pll_ops`.
- Dependencies: `clk_regmap`, `meson_parm_read/write`, `regmap_multi_reg_write`, delay helpers, and `struct meson_clk_pll_data` from `clk-pll.h`.
- Integration role: this is the generic engine behind SoC-specific PLL descriptors in `c3-pll.c` and `g12a.c`.
- Risks: several delicate behaviors are called out in code: `n == 0` yields invalid recalc, lock waits time out after about 100 ms, and failed `set_rate` retries the old rate via recursive re-entry, which the file itself labels a hack. Enable sequencing also branches on optional fields like `current_en` and `l_detect`, so descriptor completeness materially changes behavior.
- Study notes: the code supports two parameter-selection models, table-based and range-based. PCIe PLLs are special-cased because they need a fixed enable sequence and do not expose normal rate setting.
