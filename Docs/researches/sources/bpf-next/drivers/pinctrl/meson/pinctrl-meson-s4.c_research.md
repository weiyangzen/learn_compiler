# Research: sources/bpf-next/drivers/pinctrl/meson/pinctrl-meson-s4.c

Source group: `group-003012-dfe02a534787`
Grouped report: `Docs/researches/groups/group-003012-dfe02a534787_research.md`

## `sources/bpf-next/drivers/pinctrl/meson/pinctrl-meson-s4.c`
- SoC description file for Meson S4 peripheral-bank pinctrl: it enumerates pins, one-pin mux groups, function-to-group lists, bank register layouts, DT match data, and the platform driver binding to `meson_pinctrl_probe()`.
- Important symbols are the large `meson_s4_periphs_pins[]`, `meson_s4_periphs_groups[]`, `meson_s4_periphs_functions[]`, `meson_s4_periphs_banks[]`, and `meson_s4_periphs_pmx_banks[]`; `BANK_DS()` entries show that S4 drive-strength bits live in the same GPIO register block and `parse_dt = &meson_a1_parse_dt_extra` makes pull/pullen/ds share `reg_gpio`.
- Integration is entirely table-driven through Meson core helpers/macros from `pinctrl-meson.h` and `pinctrl-meson-axg-pmx.h`. Visible risks: `i2c2_groups[]` contains `"i2c2_scl_h1l,"` which does not match any defined group name, and `gen_clk_d` exists as a group but is missing from `gen_clk_groups[]`, making that mux path unreachable through the exported function list.
