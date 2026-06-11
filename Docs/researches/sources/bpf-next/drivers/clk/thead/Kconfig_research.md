# Research: sources/bpf-next/drivers/clk/thead/Kconfig

Source group: `group-001193-1f0e753bec12`
Grouped report: `Docs/researches/groups/group-001193-1f0e753bec12_research.md`

## `sources/bpf-next/drivers/clk/thead/Kconfig`
- Defines `CLK_THEAD_TH1520_AP`, a boolean clock-driver option for the T-HEAD TH1520 AP subsystem.
- It depends on `ARCH_THEAD || COMPILE_TEST` and `64BIT`, defaults on `ARCH_THEAD`, and selects `REGMAP_MMIO`, matching the implementation’s 64-bit SoC assumptions and regmap-backed MMIO driver model.
- Integration note: the help text says AP subsystem only, but the visible C file also contains a separate `"thead,th1520-clk-vo"` provider path for VO gates.
