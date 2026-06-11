# Research: sources/bpf-next/drivers/media/pci/cx88/Makefile

Source group: `group-002162-0f0fb74e9c77`
Grouped report: `Docs/researches/groups/group-002162-0f0fb74e9c77_research.md`

## `sources/bpf-next/drivers/media/pci/cx88/Makefile`
- Purpose: object composition for the `cx88` driver family.
- Important groupings: `cx88xx-objs` holds shared/card/core/I2C/audio/input logic; `cx8800-objs` is analog video/VBI; `cx8802-objs` is the shared MPEG-function transport layer.
- Build outputs: `CONFIG_VIDEO_CX88` builds `cx88xx.o` and `cx8800.o`; `CONFIG_VIDEO_CX88_MPEG` builds `cx8802.o`; feature modules add `cx88-alsa.o`, `cx88-blackbird.o`, `cx88-dvb.o`, `cx88-vp3054-i2c.o`.
- Dependencies: explicit include paths add in-tree tuner and DVB frontend headers from `drivers/media/tuners` and `drivers/media/dvb-frontends`.
- Integration role: reflects the hardware split across PCI functions: base analog/video, function-1 ALSA audio, and function-2 MPEG/DVB/encoder support.
- Risks: shared functionality is spread across multiple modules, so symbol ownership is easy to miss; `cx8802.o` is only built through the hidden MPEG Kconfig path.
- Study notes: when tracking a symbol, first decide whether it belongs to shared core (`cx88xx`), analog (`cx8800`), or MPEG-side (`cx8802` + feature module).
