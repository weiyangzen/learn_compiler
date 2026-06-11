# Research: sources/bpf-next/sound/soc/samsung/pcm.c

Source group: `group-004382-9736b41d1cac`
Grouped report: `Docs/researches/groups/group-004382-9736b41d1cac_research.md`

## `sources/bpf-next/sound/soc/samsung/pcm.c`
Purpose: Samsung S3C PCM controller driver with DMA playback/capture, clock-divider programming, and DSP_A/DSP_B framing support. Key symbols: `struct s3c_pcm_info`, `s3c_pcm_*ctrl()`, `s3c_pcm_hw_params()`, `s3c_pcm_set_fmt()/set_sysclk()/set_clkdiv()`, static `s3c_pcm[]`, and `s3c_pcm_dev_probe()`. Dependencies/integration: uses platform data for GPIO/DMA filters, `samsung_asoc_dma_platform_register()`, PCM register definitions local to the file, and registers per-instance DAIs `"samsung-pcm.0/1"`. Risks/study notes: implementation uses a global static array sized for two controllers and indexes by `pdev->id`; only 16-bit samples are accepted; idle clock gating logic is subtle and tied to `DAIFMT_CLOCK_MASK`.
