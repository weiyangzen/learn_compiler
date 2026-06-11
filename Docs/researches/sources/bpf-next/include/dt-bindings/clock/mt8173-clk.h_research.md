# Research: sources/bpf-next/include/dt-bindings/clock/mt8173-clk.h

Source group: `group-003723-1db14f122424`
Grouped report: `Docs/researches/groups/group-003723-1db14f122424_research.md`

## `sources/bpf-next/include/dt-bindings/clock/mt8173-clk.h`
Purpose: MT8173 binding header covering top/apmixed/infra/peri plus image, MM, VDEC, VENC, and VENCLT domains. Important symbols include many PLL-derived video/display clocks and APLL divider exports for audio.
Dependencies/integration: used by multiple MT8173 clock controllers, especially for multimedia/display bring-up. Risks/study notes: top-level numbering is dense and historical; subsystem groups again start at `1`, so the constants are ABI labels, not necessarily direct bit positions.
