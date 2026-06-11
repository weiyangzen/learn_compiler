# Research: sources/bpf-next/sound/soc/samsung/spdif.c

Source group: `group-004382-9736b41d1cac`
Grouped report: `Docs/researches/groups/group-004382-9736b41d1cac_research.md`

## `sources/bpf-next/sound/soc/samsung/spdif.c`
Purpose: Samsung SPDIF controller driver with playback DMA, clock-source selection, basic PM save/restore, and channel-status programming. Key symbols: `struct samsung_spdif_info`, `spdif_set_sysclk()`, `spdif_hw_params()`, `spdif_trigger()`, `spdif_shutdown()`, and `spdif_probe()`. Dependencies/integration: uses local register definitions, Samsung DMA wrapper, platform data for GPIO/DMA filter setup, and registers one playback DAI `"samsung-spdif"`. Risks/study notes: state is singleton/global (`spdif_info`, `spdif_stereo_out`); sample format support is only 16-bit PCM; sysclk ratio must be exactly one of `256/384/512`.
