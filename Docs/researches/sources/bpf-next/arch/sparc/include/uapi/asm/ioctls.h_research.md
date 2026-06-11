# Research: sources/bpf-next/arch/sparc/include/uapi/asm/ioctls.h

Source group: `group-000887-c8f8e8cfa813`
Grouped report: `Docs/researches/groups/group-000887-c8f8e8cfa813_research.md`

## `sources/bpf-next/arch/sparc/include/uapi/asm/ioctls.h`
Purpose: SPARC tty/socket/file ioctl number definitions, including SunOS-compat names. Important symbols: `TC*`, `TIOC*`, `FIO*`, Linux serial ioctls, and packet-mode flags. Integration/risk/study: many values are hard-coded to preserve historical ABI; double-underscore names intentionally mark unsupported SunOS semantics.
