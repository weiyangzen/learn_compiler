# Research: sources/binutils-gdb/gprofng/testsuite/gprofng.display/synprog/iosyn.c

Source group: `group-000477-8354494aa1e9`
Grouped report: `Docs/researches/groups/group-000477-8354494aa1e9_research.md`

## `sources/binutils-gdb/gprofng/testsuite/gprofng.display/synprog/iosyn.c`
Collection of IO-tracing workloads: `ioerror()` intentionally issues bad stdio/syscall patterns, `iofile()` and `iotest()` perform traced buffered/raw IO and write aggregate counters to global `fid2`, and `memorymap()` creates, mmaps, mutates, copies, remaps, and deletes pseudo-database files. Dependencies include `stopwatch.h`, libc/syscall IO APIs, global `fid2`, and large globals like `buffer[SIZE]`; integration-wise this feeds gprofng’s IO accounting, and risks are intentionally dangerous behavior (NULL/invalid paths, format-string misuse, leaked buffers, `MAP_FIXED` at `0x80000000`, platform-specific mmap assumptions).
