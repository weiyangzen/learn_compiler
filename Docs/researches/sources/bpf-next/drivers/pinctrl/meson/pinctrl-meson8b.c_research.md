# Research: sources/bpf-next/drivers/pinctrl/meson/pinctrl-meson8b.c

Source group: `group-003012-dfe02a534787`
Grouped report: `Docs/researches/groups/group-003012-dfe02a534787_research.md`

## `sources/bpf-next/drivers/pinctrl/meson/pinctrl-meson8b.c`
- SoC table file for Meson8b, again split into cbus and aobus domains, but with different sparse pin numbering, an undocumented DIF bank, and its own mux/function inventory.
- Key symbols are `meson8b_cbus_groups[]`, `meson8b_aobus_groups[]`, the corresponding function arrays, and bank tables such as split X/Y/DV ranges (`"X0..11"`, `"X16..21"`, etc.) that encode discontinuous numbering into separate bank descriptors.
- Integration uses the same `meson8_pmx_ops` and common Meson probe path. Study note: comments explicitly mark `GPIO_BSD_EN`, `GPIO_TEST_N`, and the DIF bank as not covered by the public datasheet, so these tables rely on implementation knowledge not explained further in this file.
