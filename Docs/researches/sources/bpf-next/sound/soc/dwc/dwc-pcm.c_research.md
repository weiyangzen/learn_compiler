# Research: sources/bpf-next/sound/soc/dwc/dwc-pcm.c

Source group: `group-004351-7abb84abb872`
Grouped report: `Docs/researches/groups/group-004351-7abb84abb872_research.md`

## `sources/bpf-next/sound/soc/dwc/dwc-pcm.c`
Purpose: Optional PIO-backed PCM component for DesignWare I2S when DMA is unavailable or deliberately not used.

Important symbols/configuration: Macro-generated `dw_pcm_tx_16/32` and `dw_pcm_rx_16/32` move stereo samples between ALSA DMA buffers and the I2S FIFO MMIO registers. `dw_pcm_hardware` constrains the PCM interface to stereo, 32/44.1/48 kHz, S16/S24/S32, fixed period rules, and a continuous managed buffer. `dw_pcm_transfer()` is IRQ-side logic that dereferences RCU-protected current substreams, updates circular pointers atomically, and signals `snd_pcm_period_elapsed()`.

Dependencies/integration: Built only with `CONFIG_SND_DESIGNWARE_PCM`; used by `dwc-i2s.c` when an IRQ is available and the driver chooses PIO. It relies on `struct dw_i2s_dev` fields from `local.h`, especially FIFO threshold, left/right register offsets, transfer callbacks, and RCU substream pointers.

Risks: PIO mode only supports 2-channel operation and uses runtime buffer memory directly from interrupt context, so throughput/latency margins are tighter than DMA mode. The 24-bit format is serviced by the 32-bit transfer helpers, so data layout assumptions come from ALSA/runtime packing. `cmpxchg()` on the pointers avoids torn updates but does not retry on contention; that is probably sufficient because only one IRQ-side producer/consumer is expected.

Study notes: This file is thin but critical for non-DMA systems. Open binds the `dw_i2s_dev` into `runtime->private_data`; `hw_params` only selects transfer function pointers and validates stereo. Start/stop just publish or clear the active substream pointers; actual MMIO traffic occurs from the IRQ handler in `dwc-i2s.c`.
