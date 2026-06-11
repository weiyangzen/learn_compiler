# Research: sources/bpf-next/sound/soc/qcom/lpass-hdmi.c

Source group: `group-004376-fcd36f378c40`
Grouped report: `Docs/researches/groups/group-004376-fcd36f378c40_research.md`

## `sources/bpf-next/sound/soc/qcom/lpass-hdmi.c`
Purpose: Shared HDMI DAI ops for LPASS HDMI/DP audio output. Important symbols: `lpass_hdmi_daiops_hw_params()` translates PCM bitwidth/rate/channels into DP metadata and channel-status words, toggles soft reset, configures legacy/parity/vbit/channel-status/DMA metadata registers, and sets stream metadata; `prepare()` and `trigger()` mainly gate stream enable and mute state. Dependencies: regmap fields prepared in the generic LPASS CPU probe, SC7180 LPASS binding constants, and `lpass.h` data structures. Integration role: exported ops object `asoc_qcom_lpass_hdmi_dai_ops` for HDMI-capable LPASS variants. Risks/study notes: accepted sample rates are limited to 32/44.1/48 kHz and accepted widths to 16/24-bit here; wider driver capabilities must be reconciled elsewhere or will fail at `hw_params()`.
