# Research: sources/bpf-next/drivers/pinctrl/realtek/Kconfig

Source group: `group-003035-af505b1c03a5`
Grouped report: `Docs/researches/groups/group-003035-af505b1c03a5_research.md`

## `sources/bpf-next/drivers/pinctrl/realtek/Kconfig`
Purpose: Build-time configuration for Realtek DHC pinctrl support.

Important symbols/configuration:
- `PINCTRL_RTD` is the core driver switch; it depends on `ARCH_REALTEK` and selects `PINMUX`, `GENERIC_PINCONF`, and `REGMAP_MMIO`.
- `PINCTRL_RTD1619B`, `PINCTRL_RTD1319D`, `PINCTRL_RTD1315E`, and `PINCTRL_RTD1625` are per-SoC frontend drivers layered on `PINCTRL_RTD`.
- All options default to `y`, so these drivers come in automatically on matching Realtek builds.

Dependencies/integration:
- The per-SoC drivers are thin wrappers over the common `pinctrl-rtd` core built by `CONFIG_PINCTRL_RTD`.

Risks:
- Defaults-to-`y` on every SoC variant increases the chance of unused built-in code on generic Realtek configs, though that is typical for arch-local drivers.
- Only `RTD1625` has a help text block; the others rely on naming clarity alone.

Study notes:
- This file establishes the split between one reusable core and multiple SoC-specific descriptor objects.
