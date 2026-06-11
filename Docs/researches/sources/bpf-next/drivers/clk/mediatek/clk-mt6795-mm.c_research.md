# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt6795-mm.c

Source group: `group-001108-b1ca38f2a5a4`
Grouped report: `Docs/researches/groups/group-001108-b1ca38f2a5a4_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt6795-mm.c`
- Purpose: MT6795 multimedia subsystem gate driver for display/MDP clocks.
- Important symbols/config: Two gate banks (`mm0_cg_regs`, `mm1_cg_regs`) and `mm_gates[]` covering SMI, MDP blocks, display engines, DSI/DPI clocks, and PWM feeds.
- Dependencies/integration: Uses platform ID table rather than OF match data for the descriptor; probe/remove are `mtk_clk_pdev_probe`/`mtk_clk_pdev_remove`.
- Risks: Parent selection mixes `mm_sel`, `pwm_sel`, `dpi0_sel`, and digital DSI names; misconfigured upstream topckgen will surface here as dead display paths.
- Study notes: Compare with MT6797 MM: same pattern, but block names and shifts evolve with SoC generation.
