# Research: sources/bpf-next/drivers/pinctrl/meson/pinctrl-meson8-pmx.c

Source group: `group-003012-dfe02a534787`
Grouped report: `Docs/researches/groups/group-003012-dfe02a534787_research.md`

## `sources/bpf-next/drivers/pinctrl/meson/pinctrl-meson8-pmx.c`
- First-generation Meson pinmux engine: enables one mux bit per group and disables competing groups for shared pins, leaving GPIO mode when no mux group is active.
- Important functions are `meson8_pmx_disable_other_groups()`, `meson8_pmx_set_mux()`, and `meson8_pmx_request_gpio()`; the code expects each `meson_pmx_group.data` to point to a `meson8_pmx_data` descriptor carrying `is_gpio/reg/bit`.
- Integration role is the `pinmux_ops` backend (`meson8_pmx_ops`) used by Meson8/Meson8b-style SoC tables. Risk: the disable path performs unchecked `regmap_update_bits()` calls in a `void` helper, so mux-clear failures are silently ignored.
