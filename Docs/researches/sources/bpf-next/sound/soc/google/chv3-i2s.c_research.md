# Research: sources/bpf-next/sound/soc/google/chv3-i2s.c

Source group: `group-004356-84d3bc4f8601`
Grouped report: `Docs/researches/groups/group-004356-84d3bc4f8601_research.md`

## `sources/bpf-next/sound/soc/google/chv3-i2s.c`
- Purpose: platform+component driver for the Google Chameleon v3 I2S block, implementing PCM buffer management, register programming, IRQ-driven period signaling, and a custom `.ack`-based producer/consumer synchronization model.
- Important symbols: MMIO register offsets define separate RX/TX ring buffers; `struct chv3_i2s_dev` keeps both BARs, substream pointers, and `tx_bytes_to_fetch`; `chv3_dma_pointer()` intentionally reports playback one frame behind; `chv3_dma_ack()` writes consumer/producer indices from ALSA appl_ptr; `chv3_i2s_isr()` reads/clears IRQ bits and calls `snd_pcm_period_elapsed()`.
- Dependencies: uses the ASoC component driver model with CPU DAI registration, DMA buffer allocation via `snd_dma_alloc_pages`, MMIO resources 0/1, and one platform IRQ. DT binding is `google,chv3-i2s`.
- Integration role: combines transport and PCM engine logic in one CPU-side ASoC component for Chameleon v3; machine drivers can bind to the single DAI named `chv3-i2s`.
- Risks: correctness depends on ring-buffer invariants. The playback “lie” in `pointer()` is deliberate to avoid full-buffer busy wait; any consumer interpreting exact hardware position could be confused. ISR assumes substream pointers are valid when IRQ bits fire.
- Study notes: this file is worth reading alongside ALSA appl_ptr/hw_ptr semantics. The comments explain why `.ack` is used as the reliable software-to-hardware pointer handoff.
