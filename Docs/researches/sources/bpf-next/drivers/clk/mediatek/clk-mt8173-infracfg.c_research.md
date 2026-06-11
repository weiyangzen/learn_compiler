# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8173-infracfg.c

Source group: `group-001109-5d81483a60b6`
Grouped report: `Docs/researches/groups/group-001109-5d81483a60b6_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8173-infracfg.c`
Purpose: implements MT8173 infracfg clocks with special early clock-provider registration for `clk13m`, plus later gate/cpumux/reset setup. Important symbols/config: `infra_clk_data` is global so early init and platform probe can share the same storage; `cpu_muxes[]` define CA53/CA72 parent selection; `infra_early_divs[]` exports `clk13m` before full driver probe using `CLK_OF_DECLARE_DRIVER`; normal probe later registers gates, cpumuxes, a provider, and a reset controller. Dependencies/integration: uses `clk-cpumux.h`, `reset.h`, and common MTK helpers; consumers can resolve `clk13m` during early boot before the platform driver binds. Risks/study notes: the deferred-placeholder mechanism (`ERR_PTR(-EPROBE_DEFER)` then `-ENOENT`) is subtle and worth understanding before changing; shared global state makes probe/remove ordering more delicate than in simple gate drivers.
