# Research: sources/bpf-next/drivers/pinctrl/uniphier/pinctrl-uniphier-core.c

Source group: `group-003068-bc99b8ebc9d5`
Grouped report: `Docs/researches/groups/group-003068-bc99b8ebc9d5_research.md`

## `sources/bpf-next/drivers/pinctrl/uniphier/pinctrl-uniphier-core.c`

- Purpose: shared UniPhier pinctrl core that turns SoC-specific `uniphier_pinctrl_socdata` tables into Linux pinctrl, pinconf, pinmux, GPIO-mux, and suspend/resume behavior.
- Important symbols: `uniphier_pinctrl_priv` owns `pctldesc`, `pctldev`, `regmap`, `socdata`, and saved register regions; `uniphier_pctlops`, `uniphier_confops`, and `uniphier_pmxops` expose the Linux pinctrl API; register bases like `UNIPHIER_PINCTRL_PINMUX_BASE`, `...DRVCTRL_BASE`, `...PUPDCTRL_BASE`, `...IECTRL_BASE` define the MMIO layout.
- Pin configuration flow: `uniphier_conf_get_drvctrl_data()` decodes per-pin `drv_data` into register/shift/mask plus allowed strength tables; bias getters/setters use `pupdctrl`; input-enable getters/setters use `iectrl` and honor `UNIPHIER_PINCTRL_CAPS_PERPIN_IECTRL`; group config just iterates pins in the selected group.
- Pinmux flow: `uniphier_pmx_set_one_mux()` always tries input-enable first, skips writes for dedicated pins (`muxval < 0`), and handles two hardware layouts depending on `UNIPHIER_PINCTRL_CAPS_DBGMUX_SEPARATE`; that cap also requires a write to `UNIPHIER_PINCTRL_LOAD_PINMUX` after mux restore/update.
- Dependencies/integration: relies on kernel `regmap`, `syscon_node_to_regmap()`, OF parent lookup, Linux pinctrl core helpers, and local helpers from `pinctrl-uniphier.h` to decode encoded pin metadata; SoC drivers only need to provide tables and call `uniphier_pinctrl_probe()`.
- Risks/study notes: many unsupported states use `BUG()`, so bad enum encoding is fatal; drive-strength set rounds down to the greatest supported value `<=` request rather than requiring exact match; non-per-pin input-enable blocks disabling shared-enable pins; suspend state coverage is table-derived in `uniphier_pinctrl_pm_init()`, so wrong pin metadata can silently omit restore regions.
