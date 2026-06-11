# Research: sources/bpf-next/drivers/clk/sprd/Kconfig

Source group: `group-001183-7dd92bf5380a`
Grouped report: `Docs/researches/groups/group-001183-7dd92bf5380a_research.md`

## `sources/bpf-next/drivers/clk/sprd/Kconfig`
- Purpose: Kconfig entrypoint for Spreadtrum/Unisoc common clock support and SoC-specific clock drivers.
- Important symbols/config: `SPRD_COMMON_CLK` selects `REGMAP_MMIO`; SoC toggles are `SPRD_SC9860_CLK`, `SPRD_SC9863A_CLK`, and `SPRD_UMS512_CLK`, each gated by `ARM64 && ARCH_SPRD` or `COMPILE_TEST`.
- Dependencies: depends on architecture symbols and the regmap MMIO subsystem.
- Integration role: controls whether the shared helper objects and per-SoC drivers are built into the kernel or modules.
- Risks: only SC9863A and UMS512 carry help text; the menu structure assumes all SoC drivers sit behind `SPRD_COMMON_CLK`.
- Study notes: `default ARCH_SPRD` makes the common layer auto-enable on native builds, while per-SoC entries default on only for matching ARM64 SPRD platforms.
