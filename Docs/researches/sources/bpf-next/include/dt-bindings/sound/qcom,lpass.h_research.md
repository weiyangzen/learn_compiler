# Research: sources/bpf-next/include/dt-bindings/sound/qcom,lpass.h

Source group: `group-003739-be2b1a7b9462`
Grouped report: `Docs/researches/groups/group-003739-be2b1a7b9462_research.md`

## `sources/bpf-next/include/dt-bindings/sound/qcom,lpass.h`
Core Qualcomm LPASS AIF/DMA/MCLK binding header. It defines MI2S interface IDs, DisplayPort RX, many codec DMA endpoints, voice-assistant DMA endpoints, and one MCLK ID, serving as a common namespace shared by SoC-specific wrappers. Risk/study note: the header mixes stream endpoint IDs and clock IDs, so consumers must use the right subset for each property.
