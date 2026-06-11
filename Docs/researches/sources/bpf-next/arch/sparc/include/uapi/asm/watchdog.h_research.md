# Research: sources/bpf-next/arch/sparc/include/uapi/asm/watchdog.h

Source group: `group-000887-c8f8e8cfa813`
Grouped report: `Docs/researches/groups/group-000887-c8f8e8cfa813_research.md`

## `sources/bpf-next/arch/sparc/include/uapi/asm/watchdog.h`
Purpose: Solaris-compatible watchdog UAPI layered on Linux watchdog support. Important symbols: `WIOCSTART`, `WIOCSTOP`, `WIOCGSTAT`, and `WD_*` status bits. Integration/risk/study: compatibility-focused, with ioctl values keyed off `WATCHDOG_IOCTL_BASE`.
