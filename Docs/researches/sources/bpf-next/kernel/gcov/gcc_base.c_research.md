# Research: sources/bpf-next/kernel/gcov/gcc_base.c

Source group: `group-003915-721e09cc581e`
Grouped report: `Docs/researches/groups/group-003915-721e09cc581e_research.md`

## `sources/bpf-next/kernel/gcov/gcc_base.c`
Minimal GCC runtime glue: `__gcov_init()` captures the first seen gcov version, logs it, links incoming `gcov_info`, and emits `GCOV_ADD` while holding `gcov_lock`. The remaining exported `__gcov_*` merge/flush/exit symbols are inert stubs kept solely to satisfy compiler-generated references. Integration role is constructor-time registration for GCC-instrumented objects; study note is that actual data handling lives in the versioned gcov backend, not here.
