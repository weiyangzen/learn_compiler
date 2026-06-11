# Research: sources/bpf-next/sound/soc/codecs/adau1372-spi.c

Source group: `group-004269-06f6c5db5395`
Grouped report: `Docs/researches/groups/group-004269-06f6c5db5395_research.md`

## `sources/bpf-next/sound/soc/codecs/adau1372-spi.c`
SPI wrapper for ADAU1372: switches the chip into SPI mode with three dummy reads, applies a read-flag override, and then calls the shared probe. The mode-switch sequence is the only nontrivial local behavior and is an important bring-up detail.
