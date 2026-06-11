# Research: sources/binutils-gdb/gdb/syscalls/mips-n64-linux.xml

Source group: `group-000362-f685b737a6ae`
Grouped report: `Docs/researches/groups/group-000362-f685b737a6ae_research.md`

## `sources/binutils-gdb/gdb/syscalls/mips-n64-linux.xml`
Generated MIPS n64 Linux syscall metadata, structurally similar to n32 but with numbering rooted at 5000 and later extensions at 5400+/4400+ style bands. It carries full Linux `groups` annotations and includes both legacy calls (`create_module`, `query_module`) and recent additions (`openat2`, `process_mrelease`, `lsm_*`, `mseal`). Dependencies are `arch/mips/kernel/syscalls/syscall_n64.tbl`, `gdb-syscalls.dtd`, and the default Linux group map. Integration role is the n64-specific syscall dictionary for GDB, separate from n32/o32 because names alone are not enough to resolve ABI meaning. Risk: dense historical accumulation plus multiple numbering epochs can hide omissions; for example, newer calls are appended far from the base range, so mechanical generation quality matters more than manual spot-checking.
