# Research: sources/bpf-next/sound/soc/qcom/lpass-sc7280.c

Source group: `group-004377-3d05bce05a82`
Grouped report: `Docs/researches/groups/group-004377-3d05bce05a82_research.md`

## `sources/bpf-next/sound/soc/qcom/lpass-sc7280.c`
- Purpose: SC7280 LPASS CPU/platform-machine driver, extending the LPASS variant model to MI2S, HDMI/DP, RXTX codec DMA, and VA codec DMA.
- Important symbols: `sc7280_lpass_cpu_dai_driver[]` adds CDC DMA RX/TX and VA capture DAIs on top of MI2S/HDMI; `sc7280_data` includes normal DMA, HDMI DMA, RXTX codec DMA, and VA codec DMA field maps.
- DMA policy: `sc7280_lpass_alloc_dma_channel()` dispatches allocation by DAI family across four bitmaps; `free_dma_channel()` clears the matching bitmap entry.
- Clock/PM flow: one bulk clock (`"core_cc_sysnoc_mport_core"`) is enabled in init and toggled via system sleep PM callbacks.
- Dependencies: same generic LPASS hooks as SC7180, plus `asoc_qcom_lpass_cdc_dma_dai_ops`.
- Integration role: this is the most feature-rich LPASS variant in the subset; it drives the codec-DMA paths that `lpass-platform.c` special-cases.
- Risks:
  - In `sc7280_lpass_alloc_dma_channel()`, the `LPASS_CDC_DMA_RX0 ... LPASS_CDC_DMA_RX9` branch finds a channel but never calls `set_bit()`, unlike the other branches. That permits duplicate RX allocations and makes `free_dma_channel()` clear a bit that may never have been set.
  - File header comment still says `lpass-sc7180.c`, which is harmless but suggests copy-forward maintenance.
- Study notes: compare this variant against SC7180 to see how codec DMA support expands the base LPASS model.
