# Research: sources/bpf-next/drivers/pinctrl/samsung/pinctrl-exynos-arm.c

Source group: `group-003057-a1671439f6aa`
Grouped report: `Docs/researches/groups/group-003057-a1671439f6aa_research.md`

## `sources/bpf-next/drivers/pinctrl/samsung/pinctrl-exynos-arm.c`
- Purpose: ARM/32-bit Exynos and S5PV210 SoC descriptor file for the generic Samsung pinctrl driver; it mostly declares per-SoC pin-bank layouts, controller instances, interrupt capabilities, and pad-retention policy.
- Important symbols: `bank_type_off`/`bank_type_alive` define register field widths and offsets; `s5pv210_pud_value_init()` overrides pull encoding; `s5pv210_retention_init()/disable()` use a mapped clock controller instead of PMU regmap; `exynos_shared_retention_refcnt` coordinates shared retention registers across controllers.
- SoC data: each SoC exports `const struct samsung_pinctrl_of_match_data ..._of_data`, built from `samsung_pin_ctrl[]` plus large `samsung_pin_bank_data[]` tables using `EXYNOS_PIN_BANK_EINTG/EINTN/EINTW`. Retention register sets are split for Exynos4 audio vs non-audio and for Exynos5420 vs older Exynos4.
- Integration role: these tables are consumed by `pinctrl-samsung.c` during probe via `of_match` + alias ID, while callbacks such as `exynos_eint_gpio_init`, `exynos_eint_wkup_init`, `exynos_pinctrl_suspend/resume`, and `exynos_retention_init` are implemented in `pinctrl-exynos.c`.
- Risks and study notes: bank ordering is contractually significant (“Must start with EINTG banks, ordered by EINT group number”), so descriptor edits can silently break interrupt routing; retention coverage differs by controller instance, so suspend/wakeup behavior must be reviewed per SoC, not assumed uniform.
