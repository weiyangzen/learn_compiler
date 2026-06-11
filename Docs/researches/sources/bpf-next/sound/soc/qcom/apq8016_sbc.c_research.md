# Research: sources/bpf-next/sound/soc/qcom/apq8016_sbc.c

Source group: `group-004376-fcd36f378c40`
Grouped report: `Docs/researches/groups/group-004376-fcd36f378c40_research.md`

## `sources/bpf-next/sound/soc/qcom/apq8016_sbc.c`
Purpose: Machine driver for APQ8016 SBC and a closely related MSM8916 QDSP6 variant. Important symbols: `apq8016_dai_init()` programs MI2S TLMM/iomux bits per interface, creates a headset jack once, sets codec mclk and jack association; `apq8016_sbc_add_ops()` installs simple init hooks, while `msm8916_qdsp6_add_ops()` rewrites backend links for QDSP6 with fixed 48 kHz/2ch/S16 constraints plus MI2S bit-clock reference counting in startup/shutdown. Dependencies: `common.h` OF-card parser, LPASS/QDSP6 DT binding IDs, `q6afe.h`, jack APIs, and MMIO resources `"mic-iomux"` / `"spkr-iomux"`. Integration role: turns DT-described frontends/backends into a registered sound card and overlays either direct-LPASS or QDSP6-specific link behavior. Risks/study notes: MI2S clock enable/disable is reference-counted per bus and depends on correct startup/shutdown pairing; iomux programming is hard-coded per interface ID.
