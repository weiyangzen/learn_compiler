# Research: sources/binutils-gdb/gdb/syscalls/sparc-linux.xml

Source group: `group-000363-ba6cd1dd9955`
Grouped report: `Docs/researches/groups/group-000363-ba6cd1dd9955_research.md`

## `sources/binutils-gdb/gdb/syscalls/sparc-linux.xml`
Generated SPARC Linux syscall table with `groups`, and it is the most ABI-idiosyncratic file in this subset. Important visible traits are coexistence of very old and newer forms (`execv` and `execve`, direct socket syscalls and later `socketcall`, `mmap` and `mmap2`, many `*32` uid/gid calls, SPARC-specific `perfctr`, `pciconfig_*`, `kern_features`), plus a heavily nonuniform numbering layout. Dependency is `gdb-syscalls.dtd` and `arch/sparc/kernel/syscalls/syscall.tbl`; integration role is the finalized syscall/group map for SPARC targets in GDB. Main risk is overgeneralizing from x86/PowerPC/Linux tables: SPARC’s naming and numbering quirks make canonicalization and feature detection especially sensitive to ABI-specific handling.
