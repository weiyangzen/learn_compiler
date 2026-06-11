# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt6765-audio.c

Source group: `group-001107-f3fda6fc1c92`
Grouped report: `Docs/researches/groups/group-001107-f3fda6fc1c92_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt6765-audio.c`
MT6765 audio leaf provider with two no-setclr banks and a small set of AFE/APLL/I2S clocks. It depends on parent names exported by the MT6765 main driver (`audio_ck`, `aud_engen1_ck`) and illustrates the common MediaTek split between root audio fabric clocks and per-interface bit clocks.
