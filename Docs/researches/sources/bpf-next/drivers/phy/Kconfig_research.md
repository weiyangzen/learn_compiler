# Research: sources/bpf-next/drivers/phy/Kconfig

Source group: `group-002972-75f519044d10`
Grouped report: `Docs/researches/groups/group-002972-75f519044d10_research.md`

## `sources/bpf-next/drivers/phy/Kconfig`
- Purpose: top-level Kconfig menu for the generic PHY subsystem and direct child drivers.
- Important symbols/config: foundational options are `PHY_COMMON_PROPS`, `PHY_COMMON_PROPS_TEST`, `GENERIC_PHY`, and `GENERIC_PHY_MIPI_DPHY`. Individual SoC/device PHY drivers select `GENERIC_PHY` as needed.
- Integration role: central dispatch point that includes vendor submenus with `source "drivers/phy/.../Kconfig"`. This file determines which PHY driver objects can ever be built.
- Dependencies: many entries gate on architecture, `OF`, `USB_SUPPORT`, `TYPEC`, `MFD_SYSCON`, `RESET_CONTROLLER`, or test configs like `KUNIT`.
- Risks/study notes: `PHY_COMMON_PROPS` is a helper library option rather than a concrete driver; consumers are expected to `select` it. The menu shape shows that vendor subtree objects under `drivers/phy/*` are still conditioned indirectly by `GENERIC_PHY` in Makefiles.
