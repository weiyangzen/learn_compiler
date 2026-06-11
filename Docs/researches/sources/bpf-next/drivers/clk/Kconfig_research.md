# Research: sources/bpf-next/drivers/clk/Kconfig

Source group: `group-001091-462e8c76b963`
Grouped report: `Docs/researches/groups/group-001091-462e8c76b963_research.md`

## `sources/bpf-next/drivers/clk/Kconfig`
Top-level clock framework configuration for `drivers/clk`: it defines capability flags (`HAVE_CLK`, `HAVE_CLK_PREPARE`, deprecated `HAVE_LEGACY_CLK`) and the main `COMMON_CLK` menu that gates nearly all common clock framework drivers. Important symbols are the per-driver `CONFIG_COMMON_CLK_*` and `CONFIG_CLK_*` options, their `depends on` platform/protocol guards, and the sourced sub-Kconfigs that fan out into vendor directories. Integration role is build-time feature selection for clock providers, protocol-backed clocks (`SCMI`, `SCPI`, `RPMI`), PMIC clocks, SoC drivers, and KUnit tests. Risks/study notes: legacy-vs-common exclusivity is enforced here; defaults such as `default ARCH_*` and `COMPILE_TEST` materially affect coverage, and KUnit entries at the bottom are the only visible test hooks in this subset.
