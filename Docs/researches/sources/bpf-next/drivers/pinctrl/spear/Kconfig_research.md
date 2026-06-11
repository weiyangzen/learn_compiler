# Research: sources/bpf-next/drivers/pinctrl/spear/Kconfig

Source group: `group-003058-a1fcb5694e2f`
Grouped report: `Docs/researches/groups/group-003058-a1fcb5694e2f_research.md`

## `sources/bpf-next/drivers/pinctrl/spear/Kconfig`
- Purpose: Kconfig menu for ST SPEAr pinctrl and PLGPIO support.
- Important symbols/config: `PINCTRL_SPEAR`, `PINCTRL_SPEAR3XX`, SoC-specific symbols like `PINCTRL_SPEAR300/310/320/1310/1340`, and `PINCTRL_SPEAR_PLGPIO`.
- Dependencies: gated by `PLAT_SPEAR`; suboptions depend on specific SPEAr machine symbols and often select `PINCTRL_SPEAR_PLGPIO`.
- Integration role: separates the generic SPEAr pinmux core from SoC pin tables and the PLGPIO controller.
- Risks: legacy platform-style dependencies mean this code is only visible on older SPEAr configs.
- Study notes: `PINCTRL_SPEAR` only selects `PINMUX`, not generic pinconf helpers, matching the visible core’s mux-focused design.
