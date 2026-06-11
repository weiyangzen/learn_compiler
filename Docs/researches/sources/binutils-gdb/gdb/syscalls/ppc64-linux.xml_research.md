# Research: sources/binutils-gdb/gdb/syscalls/ppc64-linux.xml

Source group: `group-000363-ba6cd1dd9955`
Grouped report: `Docs/researches/groups/group-000363-ba6cd1dd9955_research.md`

## `sources/binutils-gdb/gdb/syscalls/ppc64-linux.xml`
Generated 64-bit PowerPC Linux syscall table with the same grouping scheme as `ppc-linux.xml`, but it reflects a different ABI. Visible differences include `newfstatat` instead of `fstatat64`, presence of `semtimedop` at 392, and no explicit 403-423 time64 block, which fits a native 64-bit interface surface. Dependency and role match the PPC file: it is a final GDB ABI/grouping table derived from `arch/powerpc/kernel/syscalls/syscall.tbl`. Risk is treating PPC and PPC64 as interchangeable because many names line up while several numbers and syscall spellings do not.
