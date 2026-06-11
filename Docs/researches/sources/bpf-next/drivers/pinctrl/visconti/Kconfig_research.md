# Research: sources/bpf-next/drivers/pinctrl/visconti/Kconfig

Source group: `group-003069-859d64f5c301`
Grouped report: `Docs/researches/groups/group-003069-859d64f5c301_research.md`

## `sources/bpf-next/drivers/pinctrl/visconti/Kconfig`
Purpose: Kconfig entrypoints for Toshiba Visconti pinctrl support.

Important symbols/configuration: `PINCTRL_VISCONTI` is an internal bool selecting `PINMUX`, `GENERIC_PINCONF`, `GENERIC_PINCTRL_GROUPS`, and `GENERIC_PINMUX_FUNCTIONS`. `PINCTRL_TMPV7700` is the user-visible driver option gated by `OF` and `ARCH_VISCONTI || COMPILE_TEST`, defaulting on `ARCH_VISCONTI`.

Dependencies/integration: Enables the common Visconti core and TMPV7700 SoC frontend. This is the build-time switch that feeds the matching `Makefile`.

Risks/study notes: Only TMPV7700 is modeled here. The separation between `PINCTRL_VISCONTI` and `PINCTRL_TMPV7700` means common code can be built only when at least one SoC selects it.
