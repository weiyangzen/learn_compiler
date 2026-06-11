# Research: sources/bpf-next/drivers/pinctrl/meson/pinctrl-meson8-pmx.h

Source group: `group-003012-dfe02a534787`
Grouped report: `Docs/researches/groups/group-003012-dfe02a534787_research.md`

## `sources/bpf-next/drivers/pinctrl/meson/pinctrl-meson8-pmx.h`
- Small helper header for the first-generation Meson pinmux format.
- `struct meson8_pmx_data` carries the mux register/bit metadata; `GROUP()` and `GPIO_GROUP()` build `meson_pmx_group` entries with embedded compound-literal metadata and GPIO sentinel entries (`is_gpio = true`).
- Integration note: this header is what makes the large Meson8/Meson8b tables compact; the `.data` field is the bridge consumed by `pinctrl-meson8-pmx.c`.
