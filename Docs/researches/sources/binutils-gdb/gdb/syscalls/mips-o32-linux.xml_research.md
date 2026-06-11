# Research: sources/binutils-gdb/gdb/syscalls/mips-o32-linux.xml

Source group: `group-000362-f685b737a6ae`
Grouped report: `Docs/researches/groups/group-000362-f685b737a6ae_research.md`

## `sources/binutils-gdb/gdb/syscalls/mips-o32-linux.xml`
Generated MIPS o32 Linux table with `groups`, representing the most compatibility-heavy MIPS ABI in this set. Visible characteristics include classic Unix calls at 4000+, old multiplexed interfaces like `socketcall` and `ipc`, MIPS-specific entries like `cacheflush`, `cachectl`, `sysmips`, and later modern Linux additions layered on top through `openat2`, `io_uring_*`, and time64 syscalls. Dependencies are `arch/mips/kernel/syscalls/syscall_o32.tbl`, `gdb-syscalls.dtd`, and Linux default grouping data. Integration role is critical because o32 numbering and syscall surface differ materially from n32/n64 and include older compatibility interfaces that other ABIs may not expose. Risks are highest here: legacy names, missing numbers, and overlapping old/new interfaces make semantic grouping more fragile and increase the chance of stale or inconsistent annotations.
