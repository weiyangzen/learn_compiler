# Research: sources/bpf-next/arch/sh/include/mach-landisk/mach/gio.h

Source group: `group-000879-2584f21b3bdb`
Grouped report: `Docs/researches/groups/group-000879-2584f21b3bdb_research.md`

## `sources/bpf-next/arch/sh/include/mach-landisk/mach/gio.h`
LANDISK GIO userspace ABI header defining `/dev/giodrv` ioctl numbers, version, and read/write mode flags. This is stable external API surface: ioctl numbering and payload types (`unsigned char/short/long *`) are compatibility-sensitive.
