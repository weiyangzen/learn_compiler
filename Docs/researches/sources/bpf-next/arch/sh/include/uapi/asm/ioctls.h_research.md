# Research: sources/bpf-next/arch/sh/include/uapi/asm/ioctls.h

Source group: `group-000879-2584f21b3bdb`
Grouped report: `Docs/researches/groups/group-000879-2584f21b3bdb_research.md`

## `sources/bpf-next/arch/sh/include/uapi/asm/ioctls.h`
SH-specific ioctl-number header for files, tty/serial, pty, RS485, ISO7816, and legacy serial structures. This is a large userspace ABI surface with many encoded type sizes; accidental changes break compatibility immediately.
