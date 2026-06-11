# Research: sources/bpf-next/include/dt-bindings/clock/mt8183-clk.h

Source group: `group-003723-1db14f122424`
Grouped report: `Docs/researches/groups/group-003723-1db14f122424_research.md`

## `sources/bpf-next/include/dt-bindings/clock/mt8183-clk.h`
Purpose: MT8183 binding header for apmixed, topckgen, camera, infra, peri, GPU, image, MM, video, audio, IPU, and MCU domains. Important symbols include `CLK_TOP_MUX_*` top selectors and multiple IPU-specific provider groups.
Dependencies/integration: reflects a heterogeneous SoC where accelerator/IPU domains are first-class clock providers in DT. Risks/study notes: several near-duplicate infra/audio blocks resemble MT6779; care is needed not to transpose IDs between related SoCs.
