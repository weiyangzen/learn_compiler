# Research: sources/bpf-next/drivers/media/pci/saa7134/Makefile

Source group: `group-002170-5a782bb34b80`
Grouped report: `Docs/researches/groups/group-002170-5a782bb34b80_research.md`

## `sources/bpf-next/drivers/media/pci/saa7134/Makefile`
- Purpose: build description for the saa7134 driver family.
- Important symbols/config: core module `saa7134.o` is assembled from card/core/i2c/TS/audio/VBI/video sources plus optional RC input; separate modules exist for `saa7134-empress`, `saa7134-go7007`, `saa7134-alsa`, and `saa7134-dvb`.
- Dependencies/integration: include paths cover tuner, DVB frontend, and go7007 headers, matching the split optional feature modules from Kconfig.
- Risks/study notes: unlike the smaller drivers above, this subsystem is intentionally decomposed into multiple companion modules, so behavior is distributed rather than centralized.
