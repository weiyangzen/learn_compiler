# Research: sources/bpf-next/drivers/media/dvb-core/Makefile

Source group: `group-002104-24c866696b73`
Grouped report: `Docs/researches/groups/group-002104-24c866696b73_research.md`

## `sources/bpf-next/drivers/media/dvb-core/Makefile`
Purpose: build wiring for the DVB core objects, including conditional inclusion of network and VB2-backed mmap support.

Important symbols/configuration:
- `dvb-net-$(CONFIG_DVB_NET) := dvb_net.o`
- `dvb-vb2-$(CONFIG_DVB_MMAP) := dvb_vb2.o`
- `dvb-core-objs := ... $(dvb-net-y) ... $(dvb-vb2-y)`

Dependencies/integration:
- `CONFIG_DVB_MMAP` pulls `dvb_vb2.o` into `dvb-core.o`, which is the missing bridge used by `dmxdev.c`.
- `obj-$(CONFIG_DVB_CORE) += dvb-core.o` makes the whole aggregation conditional on DVB core support.

Risks:
- None algorithmic; the main study value is understanding which object files exist only in mmap-enabled DVB builds.

Study notes:
- Pair this with `Kconfig`: `DVB_MMAP` enables code paths in `dmxdev.c`, and this file determines whether the needed `dvb_vb2.o` is linked.
