# Research: sources/bpf-next/drivers/pinctrl/meson/pinctrl-meson.c

Source group: `group-003012-dfe02a534787`
Grouped report: `Docs/researches/groups/group-003012-dfe02a534787_research.md`

## `sources/bpf-next/drivers/pinctrl/meson/pinctrl-meson.c`
- Meson common core implementing pinctrl ops, pinconf ops, GPIO chip registration, DT resource parsing, and shared probe logic for multiple Meson SoCs.
- Key logic: `meson_get_bank()` resolves pin-to-bank, `meson_calc_reg_and_bit()` derives register/bit position using `meson_bit_strides[]`, pinconf setters/getters manipulate `reg_pull`, `reg_pullen`, `reg_gpio`, and optional `reg_ds`, and `meson_pinctrl_parse_dt()` maps named MMIO regions (`mux`, `gpio`, `pull`, `pull-enable`, `ds`).
- Integration role is the reusable backend for SoC tables. Risks/study notes: `meson_pinconf_group_set()` ignores return values from `meson_pinconf_set()` inside its loop, `meson_gpio_get()` ignores the `regmap_read()` return code, and `meson_map_resource()` does not check `of_property_match_string()` before using the returned index.
