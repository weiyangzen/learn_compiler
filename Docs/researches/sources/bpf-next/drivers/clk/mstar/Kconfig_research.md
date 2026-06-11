# Research: sources/bpf-next/drivers/clk/mstar/Kconfig

Source group: `group-001116-a1819175d503`
Grouped report: `Docs/researches/groups/group-001116-a1819175d503_research.md`

## `sources/bpf-next/drivers/clk/mstar/Kconfig`
- Purpose: Kconfig entries for two MStar/Sigmastar clock drivers: CPU PLL and MPLL.
- Important symbols/configuration: `MSTAR_MSC313_CPUPLL` defaults on for `ARCH_MSTARV7`; `MSTAR_MSC313_MPLL` also selects `REGMAP_MMIO`.
- Dependencies/integration: controls compilation of `clk-msc313-cpupll.o` and `clk-msc313-mpll.o`.
- Risks/study notes: no user-visible dependency between the two options; MPLL explicitly needs regmap support while CPUPLL does not.
