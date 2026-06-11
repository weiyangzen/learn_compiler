# Research: sources/bpf-next/drivers/clk/davinci/Makefile

Source group: `group-001101-061f4724f938`
Grouped report: `Docs/researches/groups/group-001101-061f4724f938_research.md`

## `sources/bpf-next/drivers/clk/davinci/Makefile`
Purpose: Kbuild wiring for TI DaVinci clock drivers.

Important symbols/configuration: guarded by `CONFIG_COMMON_CLK`; always builds generic `pll.o` and `psc.o` inside that guard, adds `da8xx-cfgchip.o`, `pll-da850.o`, and `psc-da850.o` only for matching DA8xx/DA850 arch configs.

Dependencies: Linux Kbuild config symbols `CONFIG_COMMON_CLK`, `CONFIG_ARCH_DAVINCI_DA8XX`, `CONFIG_ARCH_DAVINCI_DA850`.

Integration role: selects which generic/common pieces and SoC-specific descriptors are linked for DaVinci clock support.

Risks: `ifeq ($(CONFIG_COMMON_CLK), y)` excludes module-style `m` builds for these objects; that matches built-in clock init expectations but is easy to miss.

Study notes: `pll.o` and `psc.o` are reusable frameworks; `*-da850.o` and `da8xx-cfgchip.o` provide board/SoC data and registration hooks.
