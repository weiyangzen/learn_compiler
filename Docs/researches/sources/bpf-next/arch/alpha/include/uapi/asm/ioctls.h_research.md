# Research: sources/bpf-next/arch/alpha/include/uapi/asm/ioctls.h

Source group: `group-000676-2331da7669bb`
Grouped report: `Docs/researches/groups/group-000676-2331da7669bb_research.md`

## `sources/bpf-next/arch/alpha/include/uapi/asm/ioctls.h`
Purpose: Alpha UAPI ioctl number catalog for tty/serial/socket-style interfaces. Key symbols: `FIOCLEX`, `TCGETS`, `TIOCM*`, `TIOCSER*`, `TIOCGISO7816`, etc. Depends on `asm/ioctl.h`. Role: numeric ABI surface used directly by libc and applications. Risks/study: some values use raw literals while others use `_IO*` macros, so compatibility, not uniform style, is the priority.
