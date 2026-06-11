# Research: sources/bpf-next/sound/soc/qcom/lpass.h

Source group: `group-004377-3d05bce05a82`
Grouped report: `Docs/researches/groups/group-004377-3d05bce05a82_research.md`

## `sources/bpf-next/sound/soc/qcom/lpass.h`
- Purpose: shared LPASS internal header defining helper predicates, runtime state structs, variant description struct, limits, and exported LPASS driver entry points.
- Important symbols:
  - Limits: `LPASS_MAX_*`, buffer/channel masks for codec DMA.
  - Helpers: `is_cdc_dma_port()`, `is_rxtx_cdc_dma_port()`.
  - Runtime structs: `lpaif_i2sctl`, `lpaif_dmactl`, `lpass_data`, `lpass_variant`, `lpass_pcm_data`.
- `struct lpass_data`: central per-device state holding clocks, regmaps, IRQs, DMA-channel bitmaps, substream pointers, regmap-field handles, and HDMI/codec-DMA control groups.
- `struct lpass_variant`: hardware description table for register bases/strides, reg_fields, channel starts, clock names, DAI arrays, and SoC-specific callbacks.
- Dependencies: Linux clk/regmap/platform frameworks, Qualcomm sound dt-bindings, `common.h`, and `lpass-hdmi.h`.
- Integration role: this is the contract between generic LPASS logic and each SoC-specific implementation.
- Risks/study notes: `lpass_variant` is large and brittle, so partial initialization bugs are easy; fixed-size arrays in `lpass_data` cap supported ports/channels; packed DAI-ID range logic in the inline helpers is foundational to all register-bank dispatch.
