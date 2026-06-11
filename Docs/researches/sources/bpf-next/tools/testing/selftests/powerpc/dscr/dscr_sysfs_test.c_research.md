# Research: sources/bpf-next/tools/testing/selftests/powerpc/dscr/dscr_sysfs_test.c

Source group: `group-004659-744f079f9a96`
Grouped report: `Docs/researches/groups/group-004659-744f079f9a96_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/dscr/dscr_sysfs_test.c`
Purpose: verify that writing the global DSCR default sysfs file updates all per-CPU DSCR sysfs files. Important helpers are `check_cpu_dscr_default()` and `check_all_cpu_dscr_defaults()`, which iterate `CPU_PATH` directories and compare each `cpu*/dscr` file against the system value. Integration is sysfs-facing only; risks are assumptions about directory naming and `d_type` reliability from `readdir()`.
