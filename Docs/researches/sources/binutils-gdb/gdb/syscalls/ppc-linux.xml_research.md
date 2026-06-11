# Research: sources/binutils-gdb/gdb/syscalls/ppc-linux.xml

Source group: `group-000363-ba6cd1dd9955`
Grouped report: `Docs/researches/groups/group-000363-ba6cd1dd9955_research.md`

## `sources/binutils-gdb/gdb/syscalls/ppc-linux.xml`
Generated 32-bit PowerPC Linux syscall table with `groups` metadata layered onto each `<syscall>` when known. Important details are the mix of very old entries (`socketcall`, `oldstat`, `query_module`) with modern ones (`io_uring_*`, `landlock_*`, `futex_waitv`) and an explicit time64 block at 403-423. It depends on `gdb-syscalls.dtd` and `arch/powerpc/kernel/syscalls/syscall.tbl`, and serves as GDB’s finalized PPC/Linux ABI map plus syscall grouping/classification data. Risks: legacy and modern spellings coexist, numbers are not contiguous, and group tags must stay synchronized with the numeric table.
