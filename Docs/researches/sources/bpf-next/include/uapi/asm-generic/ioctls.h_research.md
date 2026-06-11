# Research: sources/bpf-next/include/uapi/asm-generic/ioctls.h

Source group: `group-003860-4d36496ba33d`
Grouped report: `Docs/researches/groups/group-003860-4d36496ba33d_research.md`

## `sources/bpf-next/include/uapi/asm-generic/ioctls.h`
- Purpose: generic tty/serial ioctl number definitions and related packet-mode flags.
- Important symbols/config: large table of `TC*`, `TIOC*`, `FIO*`; some modern commands use `_IOR/_IOW/_IOWR`; `FIOQSIZE` is guarded for arch conflicts.
- Dependencies/integration: depends on `linux/ioctl.h`; consumed broadly by terminal, pty, and serial userspace.
- Risks/study notes: many values are historical fixed numbers rather than `_IOC()` encodings; comments explicitly call out compatibility constraints.
