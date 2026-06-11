# Research: sources/binutils-gdb/gdb/syscalls/s390x-linux.xml

Source group: `group-000363-ba6cd1dd9955`
Grouped report: `Docs/researches/groups/group-000363-ba6cd1dd9955_research.md`

## `sources/binutils-gdb/gdb/syscalls/s390x-linux.xml`
Generated 64-bit s390x Linux syscall table with `groups`, notably slimmer than 31-bit s390 in compatibility clutter. Important differences from `s390-linux.xml` are the absence of most `*32` calls, use of `newfstatat`, and no visible time64 block at 403-423; the numbering also skips some modern IDs such as 435 and 447 in this snapshot. Dependencies are the same DTD and `arch/s390/kernel/syscalls/syscall.tbl`; its role is the finalized s390x ABI map for GDB. Risk centers on assuming “same architecture family means same table”: s390x is materially different in both numbering and exposed syscall set.
