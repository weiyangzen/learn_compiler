# Research: sources/bpf-next/sound/soc/qcom/lpass-lpaif-reg.h

Source group: `group-004377-3d05bce05a82`
Grouped report: `Docs/researches/groups/group-004377-3d05bce05a82_research.md`

## `sources/bpf-next/sound/soc/qcom/lpass-lpaif-reg.h`
- Purpose: central register-address and bitfield macro layer for LPASS LPAIF I2S, IRQ, normal DMA, HDMI DMA, and codec-DMA register banks.
- Important symbols: address composers like `LPAIF_I2SCTL_REG_ADDR`, `LPAIF_IRQ*_REG`, `LPAIF_RDMA*`, `LPAIF_WRDMA*`; interrupt bit macros `LPAIF_IRQ_PER/XRUN/ERR`; control-value enums for loopback, bit width, burst, FIFO watermark, enable, dynamic clock.
- Abstraction pattern: macros route accesses by stream direction and DAI type, including HDMI (`LPASS_DP_RX`) and codec DMA via `is_cdc_dma_port()` / `is_rxtx_cdc_dma_port()`.
- Dependencies: relies on `struct lpass_variant` field layout, ALSA `SNDRV_PCM_STREAM_*`, and DAI ID helpers/constants declared elsewhere.
- Integration role: this header is the shared address/encoding contract used by all LPASS platform and SoC-specific code.
- Risks/study notes: ternary/token-pasting macros are dense and hard to debug; channel-start subtraction in WRDMA helpers assumes callers pass valid channel IDs; incorrect `dai_id` classification can silently route accesses to the wrong register bank.
