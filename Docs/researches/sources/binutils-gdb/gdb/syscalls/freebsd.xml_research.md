# Research: sources/binutils-gdb/gdb/syscalls/freebsd.xml

Source group: `group-000362-f685b737a6ae`
Grouped report: `Docs/researches/groups/group-000362-f685b737a6ae_research.md`

## `sources/binutils-gdb/gdb/syscalls/freebsd.xml`
Generated FreeBSD syscall table for GDB, sourced from `/usr/src/sys/sys/syscall.h` per comment. The file is pure data: `<syscalls_info>` contains `<syscall>` entries keyed by `name` and numeric `number`, with occasional `alias` fields such as `freebsd11_stat` -> `stat` and `freebsd13_swapoff` -> `swapoff`. It depends on `gdb-syscalls.dtd` and on the stability of FreeBSD kernel numbering/compat shims. Integration-wise, it gives the FreeBSD target a syscall-number-to-name map, including ABI-versioned compatibility names that GDB can collapse via `alias`. Main risk is drift between generated content and the kernel source version, especially because many entries preserve legacy ABI spellings and duplicate conceptual syscalls under different numbers. Study note: the alias-heavy regions show how FreeBSD carries old ABI entry points forward rather than renumbering.
