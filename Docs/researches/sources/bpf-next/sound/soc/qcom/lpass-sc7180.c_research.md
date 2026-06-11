# Research: sources/bpf-next/sound/soc/qcom/lpass-sc7180.c

Source group: `group-004377-3d05bce05a82`
Grouped report: `Docs/researches/groups/group-004377-3d05bce05a82_research.md`

## `sources/bpf-next/sound/soc/qcom/lpass-sc7180.c`
- Purpose: SC7180 LPASS CPU/platform-machine driver definition, providing DAI inventory, DMA allocation policy, clocks, PM hooks, and a full `lpass_variant`.
- Important symbols: `sc7180_lpass_cpu_dai_driver[]` exposes Primary MI2S, Secondary MI2S, and HDMI/DP RX; variant `sc7180_data` defines all LPAIF/HDMI register offsets and reg fields.
- DMA policy: `sc7180_lpass_alloc_dma_channel()` allocates from `dma_ch_bit_map` for MI2S and `hdmi_dma_ch_bit_map` for HDMI, with separate playback/capture handling for MI2S WRDMA ranges; `free_dma_channel()` clears the matching bit.
- Clock/PM flow: `sc7180_lpass_init()` bulk-gets/enables three clocks from `clk_name`; system sleep PM ops re-enable/disable the same bulk clock set.
- Dependencies: generic LPASS probe/remove/shutdown hooks, `asoc_qcom_lpass_cpu_dai_ops`, `asoc_qcom_lpass_cpu_dai_ops2`, `asoc_qcom_lpass_hdmi_dai_ops`, DT binding `sc7180-lpass.h`.
- Integration role: concrete SoC description consumed by generic LPASS CPU/platform code; also enables HDMI-specific register-field wiring via `lpass-hdmi.h` structures.
- Risks/study notes: stream capabilities are narrowly fixed at 48 kHz with small format sets; correctness depends on the large `sc7180_data` field map matching hardware exactly, especially the HDMI control block.
