# Research: sources/bpf-next/drivers/pinctrl/cix/Kconfig

Source group: `group-002996-ec5ddac2f7be`
Grouped report: `Docs/researches/groups/group-002996-ec5ddac2f7be_research.md`

## `sources/bpf-next/drivers/pinctrl/cix/Kconfig`
Purpose: Kconfig for the Cix Sky1 pinctrl stack. Important configuration: hidden `PINCTRL_SKY1_BASE` selects generic pinctrl/pinmux/pinconf helpers plus `REGMAP`; visible `PINCTRL_SKY1` depends on `ARCH_CIX || COMPILE_TEST` and `HAS_IOMEM`, selecting the base. Integration role: separates shared base logic from SoC-specific frontend(s). Study notes: despite selecting `REGMAP`, the visible base implementation in this subset uses raw MMIO, so the SoC-specific file not shown may be where regmap becomes relevant.
