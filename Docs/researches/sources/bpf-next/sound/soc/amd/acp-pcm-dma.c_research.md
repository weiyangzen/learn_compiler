# Research: sources/bpf-next/sound/soc/amd/acp-pcm-dma.c

Source group: `group-004262-cbd41ee04f0f`
Grouped report: `Docs/researches/groups/group-004262-cbd41ee04f0f_research.md`

## `sources/bpf-next/sound/soc/amd/acp-pcm-dma.c`
Purpose: older AMD ACP 2.x PCM DMA platform driver, directly programming ACP SRAM, page tables, descriptors, DMA channels, I2S routing, interrupts, and PM.

- Important symbols: hardware profiles `acp_pcm_hardware_*`, low-level helpers (`acp_reg_read/write`, `config_acp_dma_channel`, `config_dma_descriptor_in_sram`, `acp_pte_config`, `acp_dma_start/stop`, `acp_init/deinit`), IRQ handler `dma_irq_handler()`, PCM callbacks (`acp_dma_open/hw_params/prepare/trigger/pointer/delay/close`), and driver probe/remove/PM ops.
- Dependencies: ACP register masks from `acp.h`, platform data carrying `asic_type`, ALSA SoC component callbacks, runtime PM, and direct MMIO access to ACP DMA/I2S blocks.
- Integration role: registers as ASoC platform `"acp_audio_dma"`, receives per-stream routing metadata from machine drivers via `struct acp_platform_info`, builds ACP page tables/descriptors against ALSA DMA buffers, and advances periods from ACP DMA interrupts.
- Risks: this file is hardware-critical and stateful; descriptor indices, SRAM banks, and byte-counter math are manually coordinated; a duplicate `#define DRV_NAME` exists; capture period handling reprograms descriptor channels in IRQ context; bank power management differs by ASIC type and is easy to regress.
- Study notes: split the model into three layers: ALSA PCM callbacks decide routing, DMA descriptor setup maps system RAM to ACP SRAM to I2S, and IRQ/pointer logic reports progress back to ALSA.
