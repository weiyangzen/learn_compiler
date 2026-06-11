# Research: sources/binutils-gdb/gdb/syscalls/netbsd.xml

Source group: `group-000363-ba6cd1dd9955`
Grouped report: `Docs/researches/groups/group-000363-ba6cd1dd9955_research.md`

## `sources/binutils-gdb/gdb/syscalls/netbsd.xml`
Generated NetBSD syscall catalog for GDB, rooted at `<syscalls_info>` with `name` and `number` only. Important visible patterns are heavy compatibility/versioned entries (`compat_*`, `__*`, `_lwp_*`) plus newer calls like `memfd_create`, `epoll_*`, and `__kevent100`; numbering is sparse and climbs past 500. Dependency is `gdb-syscalls.dtd` and the commented NetBSD source `/usr/src/sys/sys/syscall.h`; its integration role is an ABI lookup table for NetBSD syscall naming/number mapping. Main risk is assuming Linux-style canonical naming or dense numbering: many names are compatibility shims rather than current primary interfaces.
