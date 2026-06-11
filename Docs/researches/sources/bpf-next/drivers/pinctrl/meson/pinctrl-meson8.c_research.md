# Research: sources/bpf-next/drivers/pinctrl/meson/pinctrl-meson8.c

Source group: `group-003012-dfe02a534787`
Grouped report: `Docs/researches/groups/group-003012-dfe02a534787_research.md`

## `sources/bpf-next/drivers/pinctrl/meson/pinctrl-meson8.c`
- SoC table file for Meson8/Meson8m2, split into cbus and always-on bus domains, with pin lists, mux groups, function lists, bank register layout, DT matches, and a built-in platform driver.
- Important configuration is the dual `meson8_cbus_pinctrl_data` / `meson8_aobus_pinctrl_data`; the AO domain uses `parse_dt = &meson8_aobus_parse_dt_extra`, meaning pull-enable aliases pull registers there.
- Integration is through `meson8_pmx_ops` plus the common Meson core. Visible risks: `i2s_groups[]` contains names like `"i2s_out_ch23_pins"` instead of group names like `i2s_out_ch23`, which would break function-group resolution, and the same cbus table advertises several groups explicitly noted as Meson8m2-only.
