# Research: sources/bpf-next/sound/soc/qcom/Makefile

Source group: `group-004376-fcd36f378c40`
Grouped report: `Docs/researches/groups/group-004376-fcd36f378c40_research.md`

## `sources/bpf-next/sound/soc/qcom/Makefile`
Purpose: Build rules for Qualcomm LPASS platform pieces, machine drivers, helper libraries, and the QDSP6 subdirectory. Important symbols: separate objects for `lpass-cpu`, `lpass-cdc-dma`, `lpass-hdmi`, `lpass-platform`, SoC LPASS variants, machine cards, common helpers, SoundWire helpers, and offload utils. Integration role: mirrors the layered Kconfig organization. Study note: DSP code is delegated into `qdsp6/`.
