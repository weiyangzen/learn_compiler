# Research: sources/bpf-next/drivers/pinctrl/meson/pinctrl-meson.h

Source group: `group-003012-dfe02a534787`
Grouped report: `Docs/researches/groups/group-003012-dfe02a534787_research.md`

## `sources/bpf-next/drivers/pinctrl/meson/pinctrl-meson.h`
- Shared Meson pinctrl ABI header defining the data model consumed by SoC description files and common/core pinmux implementations.
- Important types are `meson_pmx_group`, `meson_pmx_func`, `meson_reg_desc`, `meson_bank`, `meson_pinctrl_data`, and `meson_pinctrl`; macros `FUNCTION()`, `BANK_DS()`, `BANK()`, and `MESON_PIN()` are the main table-construction helpers.
- Dependencies/integration: all Meson SoC files populate `meson_pinctrl_data` with these structures and pass it to `meson_pinctrl_probe()`. Visible documentation risk: the comment above `struct meson_pmx_group` still describes fields (`is_gpio`, `reg`, `bit`, `domain`) that no longer exist in the struct.
