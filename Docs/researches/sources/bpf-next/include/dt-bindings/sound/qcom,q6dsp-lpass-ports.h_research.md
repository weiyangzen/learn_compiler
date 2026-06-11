# Research: sources/bpf-next/include/dt-bindings/sound/qcom,q6dsp-lpass-ports.h

Source group: `group-003739-be2b1a7b9462`
Grouped report: `Docs/researches/groups/group-003739-be2b1a7b9462_research.md`

## `sources/bpf-next/include/dt-bindings/sound/qcom,q6dsp-lpass-ports.h`
Large Qualcomm audio port/clock binding header. It defines LPASS virtual port IDs across HDMI/DisplayPort, Slimbus, MI2S, many TDM lanes, USB, codec DMA, LPI MI2S, plus a large clock-ID namespace and clock-attribute constants; this is central ABI for Qualcomm audio DSP and LPASS graphing. Risks: extremely broad flat namespaces, aliasing like `DISPLAY_PORT_RX_0`, and distinct subspaces (ports, clocks, attributes) in one file make misuse easy.
