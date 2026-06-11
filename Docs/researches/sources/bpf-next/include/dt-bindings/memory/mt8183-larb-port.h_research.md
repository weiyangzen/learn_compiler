# Research: sources/bpf-next/include/dt-bindings/memory/mt8183-larb-port.h

Source group: `group-003732-b23acd1ddc48`
Grouped report: `Docs/researches/groups/group-003732-b23acd1ddc48_research.md`

## `sources/bpf-next/include/dt-bindings/memory/mt8183-larb-port.h`
Purpose: MT8183 M4U binding map, including display, VDEC, two VPU larbs, VENC, image pipeline/WPE/DPE/MFB/RSC/OWE, and raw camera blocks. It depends on [`mtk-memory-port.h`](#). Risks/study notes: the VPU and camera blocks add many semantically similar names, so keeping larb ownership straight matters more than the raw numbering.
