# Research: sources/bpf-next/drivers/media/rc/lirc_dev.c

Source group: `group-002232-f6089d1928e0`
Grouped report: `Docs/researches/groups/group-002232-f6089d1928e0_research.md`

## `sources/bpf-next/drivers/media/rc/lirc_dev.c`
Purpose: core LIRC character-device bridge for rc-core, handling userspace read/write/ioctl/poll over `/dev/lirc*` and funneling raw/scancode events between kernel IR devices and userspace. Important symbols/configuration: `lirc_raw_event()`, `lirc_scancode_event()`, `lirc_transmit()`, `lirc_ioctl()`, per-open `struct lirc_fh` FIFOs, `lirc_register()/lirc_unregister()`, and `LIRCBUF_SIZE`. Dependencies are deep: rc-core internals (`rc-core-priv.h`), `uapi/linux/lirc.h`, KFIFO, cdev/class infrastructure, and optional BPF via `lirc_bpf_run()`. Risks/study notes: transmit validates duration sums and scancode encodability carefully, but read/write paths rely on correct driver_type setup; the gap-synthesis path for raw IR exists only for backwards compatibility and is intentionally invisible to BPF.
