# Research: sources/bpf-next/tools/testing/selftests/sched_ext/maybe_null.bpf.c

Source group: `group-004666-2d76afdbae23`
Grouped report: `Docs/researches/groups/group-004666-2d76afdbae23_research.md`

## `sources/bpf-next/tools/testing/selftests/sched_ext/maybe_null.bpf.c`
Purpose: positive verifier test for `PTR_MAYBE_NULL` handling in `.dispatch` and `.yield` callbacks. Key symbols: `maybe_null_success_dispatch()` guards `p != NULL`, `maybe_null_success_yield()` guards `to`, and struct_ops `maybe_null_success`. Integration: companion negative skeletons intentionally omit the null checks. Study note: no runtime scheduler assertions; this file exists mainly to compile/load cleanly.
