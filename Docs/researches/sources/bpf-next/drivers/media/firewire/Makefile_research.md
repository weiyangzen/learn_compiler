# Research: sources/bpf-next/drivers/media/firewire/Makefile

Source group: `group-002128-f13df4ed3661`
Grouped report: `Docs/researches/groups/group-002128-f13df4ed3661_research.md`

## `sources/bpf-next/drivers/media/firewire/Makefile`
- Purpose: build rules for FireWire media drivers.
- Important symbols/configuration: `obj-$(CONFIG_DVB_FIREDTV) += firedtv.o`; composite object pulls in `firedtv-avc.o firedtv-ci.o firedtv-dvb.o firedtv-fe.o firedtv-fw.o`, with `firedtv-rc.o` added when `CONFIG_DVB_FIREDTV_INPUT` is enabled.
- Dependencies: directly mirrors the Kconfig options.
- Integration role: shows `firedtv` is a multi-file module with optional RC support.
- Risks: none in logic; main value is dependency visibility.
- Study notes: file grouping cleanly reflects AV/C control, CA, DVB core, frontend, FireWire backend, and RC handling split.
