# Research: sources/bpf-next/drivers/pinctrl/meson/Kconfig

Source group: `group-003010-a1f28c6d539e`
Grouped report: `Docs/researches/groups/group-003010-a1f28c6d539e_research.md`

## `sources/bpf-next/drivers/pinctrl/meson/Kconfig`
- Purpose: build-time configuration menu for Amlogic/Meson pinctrl drivers.
- Important symbols/configuration: top-level `PINCTRL_MESON` menuconfig selects `PINMUX`, `PINCONF`, `GENERIC_PINCONF`, `GPIOLIB`, `REGMAP_MMIO`; SoC options include legacy `MESON8*`, `GX*`, `AXG`, `G12A`, `A1`, `S4`, `AMLOGIC_A4`, `AMLOGIC_C3`, `AMLOGIC_T7`.
- Dependencies: mostly `ARM64 || COMPILE_TEST` for newer parts, `ARM || COMPILE_TEST` for Meson8-era parts, and `OF`.
- Integration role: controls which object files from the Meson makefile are compiled and whether helper PMX layers (`PINCTRL_MESON8_PMX`, `PINCTRL_MESON_AXG_PMX`) are pulled in.
- Risks: `PINCTRL_AMLOGIC_A4` is `bool`, unlike most other SoC drivers here which are `tristate`, so it cannot be modularized independently. Help text claims new SoCs need only DTS additions, but the visible makefile still builds a dedicated `pinctrl-amlogic-a4.o`.
- Study notes: the hidden helper configs (`*_PMX`) are implementation detail toggles selected by front-facing SoC options; they are not meant for direct user selection.
