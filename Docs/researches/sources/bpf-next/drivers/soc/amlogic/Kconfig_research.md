# Research: sources/bpf-next/drivers/soc/amlogic/Kconfig

Source group: `group-003285-2febf5924e39`
Grouped report: `Docs/researches/groups/group-003285-2febf5924e39_research.md`

## `sources/bpf-next/drivers/soc/amlogic/Kconfig`
- Purpose: Amlogic SoC submenu defining canvas, clock-measure, and SoC info options.
- Important symbols/configuration: `MESON_CANVAS`, `MESON_CLK_MEASURE`, `MESON_GX_SOCINFO`, `MESON_MX_SOCINFO`; several default to `ARCH_MESON` and select `REGMAP_MMIO` or `SOC_BUS`.
- Dependencies: mostly `ARCH_MESON` or `COMPILE_TEST`; GX/MX socinfo split by ARM64 vs ARM family.
- Integration role: enables the Amlogic drivers implemented in the adjacent source files.
- Risks/study notes: `MESON_GX_SOCINFO` and `MESON_MX_SOCINFO` are `bool`, so they are built-in only.
