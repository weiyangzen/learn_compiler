# Research: sources/bpf-next/include/dt-bindings/clock/mt6779-clk.h

Source group: `group-003723-1db14f122424`
Grouped report: `Docs/researches/groups/group-003723-1db14f122424_research.md`

## `sources/bpf-next/include/dt-bindings/clock/mt6779-clk.h`
Purpose: MT6779 clock binding header for topckgen, apmixed, camera, infra, GPU, image, IPE, MM, VDEC/VENC, and audio. Important symbols include expansive `CLK_TOP_*` PLL-derived outputs and selector clocks, plus multimedia subsystem gates.
Dependencies/integration: used by the MT6779 clock framework to keep array positions stable across many providers. Risks/study notes: many groups start at `1`, leaving `0` unused; that is ABI-relevant and likely mirrors hardware bit layouts or historical kernel ordering.
