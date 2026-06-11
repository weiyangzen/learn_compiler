# Research: sources/bpf-next/drivers/platform/x86/hdaps.c

Source group: `group-003084-d40ce43392f5`
Grouped report: `Docs/researches/groups/group-003084-d40ce43392f5_research.md`

## `sources/bpf-next/drivers/platform/x86/hdaps.c`
- Purpose: legacy ThinkPad HDAPS platform driver for an ISA/I/O-port accelerometer; exposes sensor readings via sysfs and as a polled `input` absolute device.
- Important symbols/config: hard-coded port map at `0x1600-0x162f`; refresh handshake helpers `__device_refresh[_sync]`, `__device_complete`; calibration state `rest_x/rest_y`; invert mask `hdaps_invert`; DMI whitelist with per-model axis inversion; module param `invert`.
- Dependencies/integration: uses raw port I/O (`inb/inw/outb`), `platform_driver` + synthetic `platform_device`, input polling (`input_setup_polling`), sysfs attribute group, DMI gating, PM resume re-init, and exclusive `request_region()`.
- Risks/study notes: protocol is reverse-engineered and timing-sensitive (`udelay`, latch polling); many magic values/ports are unexplained; several sysfs paths use plain `sprintf`; `hdaps_invert_store()` recalibrates without holding `hdaps_mtx`; only whitelisted systems load unless forced by code changes elsewhere.
