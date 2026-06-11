# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/exceptions_ext.c

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/exceptions_ext.c`
Purpose: extension/freplace compatibility matrix for exception-capable program types. Important symbols are placeholder attachment targets (`pfentry`, `throwing_fentry`, `pfexit`, `throwing_fexit`, `pfmod_ret`, `throwing_fmod_ret`), callback `exception_cb()`, and freplace programs `extension()`, `throwing_exception_cb_extension()`, `throwing_extension()`; integration is loader/runtime validation of exceptions across tracing extension points.
