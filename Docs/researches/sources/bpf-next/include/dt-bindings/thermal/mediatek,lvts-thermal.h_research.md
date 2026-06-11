# Research: sources/bpf-next/include/dt-bindings/thermal/mediatek,lvts-thermal.h

Source group: `group-003739-be2b1a7b9462`
Grouped report: `Docs/researches/groups/group-003739-be2b1a7b9462_research.md`

## `sources/bpf-next/include/dt-bindings/thermal/mediatek,lvts-thermal.h`
Large MediaTek LVTS thermal binding header enumerating thermal sensor indices per SoC family (`MT7987`, `MT7988`, `MT8186`, `MT8188`, `MT8195`, `MT8192`, `MT8196`). Integration is with LVTS thermal-zone/channel mapping in DTS and drivers. Main study note: each SoC block restarts numbering from zero, so IDs are controller-family-local rather than globally comparable.
