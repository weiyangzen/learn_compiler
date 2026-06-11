# Research: sources/bpf-next/sound/soc/xilinx/xlnx_formatter_pcm.c

Source group: `group-004401-5b016fbaa2fb`
Grouped report: `Docs/researches/groups/group-004401-5b016fbaa2fb_research.md`

## `sources/bpf-next/sound/soc/xilinx/xlnx_formatter_pcm.c`
- Purpose: ASoC PCM/platform driver for Xilinx audio formatter IP, handling ring-buffer programming, IRQ-driven period completion, clock ratio setup, and optional AES channel-status parsing.
- Important symbols: `struct xlnx_pcm_drv_data` stores MMIO base, direction presence, IRQs, stream pointers, and `sysclk`; `xlnx_formatter_pcm_open()` reads core config to derive transfer mode/channel limit and enables IOC IRQs; `xlnx_formatter_pcm_hw_params()` programs DMA buffer addresses, data width, active channels, periods, and per-channel byte count; MM2S/S2MM IRQ handlers call `snd_pcm_period_elapsed()`.
- Dependencies/integration: component driver only, intended to pair with external Xilinx I2S/SPDIF DAIs. Uses DT-named IRQs (`irq_mm2s`, `irq_s2mm`) and clock `s_axi_lite_aclk`.
- Risks: control register bitfields are ORed in `hw_params()` without clearing prior width/channel fields first, so repeated reconfiguration could accumulate stale bits; `kzalloc_obj(*stream_data)` relies on newer allocation helpers; close path ignores reset failure for return code.
- Study notes: transfer-mode constants (`AES_TO_AES`, `AES_TO_PCM`, `PCM_TO_PCM`, `PCM_TO_AES`) are inferred from hardware config bits, not ALSA format selection.
