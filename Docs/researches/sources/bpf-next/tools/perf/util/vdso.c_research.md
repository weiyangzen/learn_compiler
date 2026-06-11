# Research: sources/bpf-next/tools/perf/util/vdso.c

Source group: `group-004563-d0a530b76582`
Grouped report: `Docs/researches/groups/group-004563-d0a530b76582_research.md`

## `sources/bpf-next/tools/perf/util/vdso.c`
Extracts live vDSO images into temporary files, handles 32-bit/x32 compat helpers on 64-bit hosts, registers resulting DSOs on a machine, and cleans them up on exit. Important functions are `machine__findnew_vdso`, `machine__exit_vdso`, `machine__find_vdso`, compat-copy helpers, and `dso__is_vdso`. Dependencies include map scanning (`find-map.c`), machine/thread DSO type detection, temp-file I/O, external helper binaries like `perf-read-vdso32`, and DSO registration. Risks are platform/build sensitivity, temp-file lifecycle, and reliance on helper executables for compat vDSOs.
