# Research: sources/bpf-next/sound/pci/ca0106/ca0106_main.c

Source group: `group-004239-450d2e2ba9b1`
Grouped report: `Docs/researches/groups/group-004239-450d2e2ba9b1_research.md`

## `sources/bpf-next/sound/pci/ca0106/ca0106_main.c`
- Purpose: main CA0106 ALSA driver implementation for card discovery, register access, chip init, PCM, AC97, MIDI, IRQ handling, and PM.
- Important symbols/configuration: board table `ca0106_chip_details`; hardware capabilities `snd_ca0106_playback_hw` / `snd_ca0106_capture_hw`; indexed register helpers `snd_ca0106_ptr_read/write`; serial-bus helpers `snd_ca0106_spi_write()` and `snd_ca0106_i2c_write()`; per-stream open/prepare/trigger/pointer ops; card init `ca0106_init_chip()`; probe path `snd_ca0106_create()` / `__snd_ca0106_probe()`.
- Dependencies/integration: relies on `ca0106.h`, AC97 layer, ALSA PCM/core/info, PCI DMA, and the separate mixer/proc/MIDI helper modules. Probe creates four duplex PCM devices, optional AC97 mixer, custom mixer layer, MIDI A, and optional proc entries before registering the card.
- Risks: comments document known unload/stability issues and incomplete feature coverage; several settings are global (`HCFG_*`, some SPDIF/rate bits) even when manipulated from per-substream paths; `snd_ca0106_pcm_prepare_playback()` writes `PLAYBACK_PERIOD_SIZE` and then immediately writes `0`; interrupt dispatch assumes simple half/full-period masks; many `FIXME` markers indicate incomplete understanding of DMA stop and format/rate interactions.
- Study notes: follow `ca0106_init_chip()` first for default routing/muting/GPIO/I2C/SPI policy, then `snd_ca0106_pcm_prepare_*()` and `snd_ca0106_interrupt()` for the active audio path.
