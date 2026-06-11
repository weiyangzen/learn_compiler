# Research: sources/binutils-gdb/gdb/syscalls/s390-linux.xml

Source group: `group-000363-ba6cd1dd9955`
Grouped report: `Docs/researches/groups/group-000363-ba6cd1dd9955_research.md`

## `sources/binutils-gdb/gdb/syscalls/s390-linux.xml`
Generated 31-bit s390 Linux syscall table with `groups` metadata and a visibly compatibility-heavy ABI surface. Important symbols include many `*32` uid/gid calls, time64 syscalls at 403-423, older `timerfd` naming, and s390-specific entries like `s390_runtime_instr`, `s390_pci_mmio_*`, `s390_guarded_storage`, and `s390_sthyi`. It depends on `gdb-syscalls.dtd` and `arch/s390/kernel/syscalls/syscall.tbl`, and serves as GDB’s finalized 31-bit s390 syscall/group map. Risks: this file mixes legacy, compatibility, and modern interfaces densely, so using it interchangeably with s390x would mis-handle numbers and canonical names.
