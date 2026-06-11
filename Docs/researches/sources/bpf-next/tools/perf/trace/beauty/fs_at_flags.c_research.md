# Research: sources/bpf-next/tools/perf/trace/beauty/fs_at_flags.c

Source group: `group-004541-cd76e1cb68c7`
Grouped report: `Docs/researches/groups/group-004541-cd76e1cb68c7_research.md`

## `sources/bpf-next/tools/perf/trace/beauty/fs_at_flags.c`
Purpose: pretty-printers for `AT_*` flag sets used by multiple *at syscalls, with a separate path for `faccessat2` because `AT_EACCESS` aliases `AT_REMOVEDIR`. Important symbols are generated `fs_at_flags_array.c`, `syscall_arg__scnprintf_fs_at_flags`, `faccessat2__scnprintf_flags`, and `syscall_arg__scnprintf_faccessat2_flags`; dependencies include `linux/fcntl.h` and a local compatibility define for `AT_EACCESS`. Study note: the alias handling explains why one shared string table is insufficient for all call sites.
