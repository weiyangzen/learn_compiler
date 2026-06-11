# Research: sources/bpf-next/drivers/pinctrl/samsung/pinctrl-exynos-arm64.c

Source group: `group-003057-a1671439f6aa`
Grouped report: `Docs/researches/groups/group-003057-a1671439f6aa_research.md`

## `sources/bpf-next/drivers/pinctrl/samsung/pinctrl-exynos-arm64.c`
- Purpose: ARM64/modern Exynos, Google GS101, ExynosAuto, Tesla FSD, and ARTPEC descriptor file; like the ARM version, it is primarily declarative SoC metadata plus a few shared bank-type/retention definitions.
- Important symbols: multiple bank-type variants (`exynos5433_*`, `exynos7870_bank_type_alive`, `exynos850_*`, `exynos8895_*`, `artpec_bank_type_off`) capture SoC-specific register encoding changes; `no_retention_data` is a deliberate “PMU-backed but empty” retention policy for GS101/ExynosAuto V920 paths.
- SoC data: each family defines controller-local bank arrays and `samsung_pin_ctrl[]` with selectively enabled hooks such as `exynos_eint_gpio_init`, `exynos_eint_wkup_init`, `gs101_pinctrl_suspend/resume`, or `exynosautov920_pinctrl_suspend/resume`; GS101/ExynosAuto V920 also use special bank macros carrying filter or per-bank EINT register offsets.
- Dependencies: depends on `pinctrl-exynos.h` macros and the runtime interrupt/suspend helpers in `pinctrl-exynos.c`; PMU retention register constants come from `exynos-regs-pmu.h`.
- Risks and study notes: this file is table-heavy and easy to regress by off-by-one bank size/offset mistakes; wakeup-capable banks, extra resource indices, and custom suspend hooks are mixed per-controller, so review by controller domain name (`ALIVE`, `CMGP`, `PERIC`, etc.) rather than by SoC alone.
