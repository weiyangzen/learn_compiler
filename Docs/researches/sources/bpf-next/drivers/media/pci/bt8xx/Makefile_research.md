# Research: sources/bpf-next/drivers/media/pci/bt8xx/Makefile

Source group: `group-002155-49d3cd7dca29`
Grouped report: `Docs/researches/groups/group-002155-49d3cd7dca29_research.md`

## `sources/bpf-next/drivers/media/pci/bt8xx/Makefile`
- Purpose: build manifest for the bt8xx subtree.
- Important symbols/configuration: `bttv-objs` aggregates the analog core pieces including `btcx-risc.o` and audio/GPIO support; `obj-$(CONFIG_VIDEO_BT848)` emits `bttv.o`; `obj-$(CONFIG_DVB_BT8XX)` emits `bt878.o`, `dvb-bt8xx.o`, `dst.o`, `dst_ca.o`.
- Dependencies: adds include paths for `drivers/media/dvb-frontends` and `drivers/media/tuners`.
- Integration role: shows that `bt878.c` is compiled only for the DVB transport side, while the shared Bt8xx register layer and board definitions live under `bttv.o`.
- Risks: the explicit `ccflags-y` include path dependency is a sign of cross-directory coupling; renames in frontends/tuners headers can break this subtree without local source changes.
- Study notes: `btcx-risc.o` is shared utility code reused by `bttv`.
