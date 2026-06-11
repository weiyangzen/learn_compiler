# Research: sources/bpf-next/drivers/pinctrl/nxp/Kconfig

Source group: `group-003015-5fd9fcc69f93`
Grouped report: `Docs/researches/groups/group-003015-5fd9fcc69f93_research.md`

## `sources/bpf-next/drivers/pinctrl/nxp/Kconfig`
Purpose: Kconfig plumbing for NXP S32 pinctrl drivers.

Important symbols/configuration: hidden core symbol `PINCTRL_S32CC` depends on `ARCH_S32 && OF` and selects `GENERIC_PINCTRL_GROUPS`, `GENERIC_PINMUX_FUNCTIONS`, `GENERIC_PINCONF`, and `REGMAP_MMIO`. User-facing `PINCTRL_S32G2` also depends on `ARCH_S32 && OF`, selects the core, and enables the S32G2 family driver.

Integration role: this split mirrors the code layout: common core in `pinctrl-s32cc.c`, SoC wrapper in `pinctrl-s32g2.c`.

Risks: `PINCTRL_S32CC` is non-prompted, so it only exists through SoC-specific selection. Any future S32 SoC must add its own visible symbol and select the core.

Study notes: nothing dynamic here; it is purely build-time composition.
