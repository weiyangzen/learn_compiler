# Research: sources/bpf-next/tools/include/nolibc/sys/ioctl.h

Source group: `group-004420-ce0109cfa5ce`
Grouped report: `Docs/researches/groups/group-004420-ce0109cfa5ce_research.md`

## `sources/bpf-next/tools/include/nolibc/sys/ioctl.h`
Purpose: ioctl syscall wrapper.

Important symbols/configuration: raw `_sys_ioctl`, macro `ioctl(fd, cmd, arg)` returning `__sysret(...)`.

Dependencies/integration: depends on `../sys.h` and `<linux/ioctl.h>`.

Risks/study notes: defined as a macro, not a variadic function, so call-site type behavior differs from libc.
