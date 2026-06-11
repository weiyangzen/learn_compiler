# Research: sources/bpf-next/arch/arm/mach-omap2/hdq1w.c

Source group: `group-000703-4e8c2b48a664`
Grouped report: `Docs/researches/groups/group-000703-4e8c2b48a664_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/hdq1w.c`
- Purpose: custom reset sequence for the HDQ1W/1-wire block.
- Important symbols: `omap_hdq1w_reset()`, `HDQ_CTRL_STATUS_OFFSET`, `HDQ_CTRL_STATUS_CLOCKENABLE_SHIFT`.
- Dependencies: `omap_hwmod_softreset()`, hwmod register read/write, reset-done polling macros from `prm.h/common.h`.
- Integration role: hwmod reset callback compensating for undocumented requirement that the internal module clock gate be enabled during reset.
- Risks: always returns 0 even if timeout hits; reset correctness depends on undocumented clock-enable side effect noted in comments.
