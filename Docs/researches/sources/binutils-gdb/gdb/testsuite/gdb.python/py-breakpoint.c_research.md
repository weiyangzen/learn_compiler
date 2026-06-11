# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-breakpoint.c

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-breakpoint.c`
Rich breakpoint API target in C++. Key symbols include namespace-scoped `foo_ns::multiply`, global `multiply`, `add`, throwing `do_throw`, and probe-enabled loop in `main` that repeatedly calls multiply/add and optionally emits `DTRACE_PROBE1`. Depends optionally on `sys/sdt.h` under `USE_PROBES`. Study focus is breakpoints on overloaded/namespaced functions, exception paths, and probe integration.
