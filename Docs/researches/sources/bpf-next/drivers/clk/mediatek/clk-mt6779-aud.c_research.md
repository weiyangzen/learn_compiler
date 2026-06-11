# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt6779-aud.c

Source group: `group-001107-f3fda6fc1c92`
Grouped report: `Docs/researches/groups/group-001107-f3fda6fc1c92_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt6779-aud.c`
MT6779 audio provider with two no-setclr banks and a broader audio clock set than MT6765, including APLL2 tuner, TDM, ASRC, high-res ADC/DAC, and third-DAC signals. It depends on multiple top-level parents (`audio_sel`, `aud_eng1_sel`, `aud_eng2_sel`, `audio_h_sel`) and is a good study target for how richer audio topologies are layered on the same generic gate framework.
