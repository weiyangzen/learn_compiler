# Research: sources/bpf-next/tools/testing/selftests/sched_ext/maybe_null_fail_yld.bpf.c

Source group: `group-004666-2d76afdbae23`
Grouped report: `Docs/researches/groups/group-004666-2d76afdbae23_research.md`

## `sources/bpf-next/tools/testing/selftests/sched_ext/maybe_null_fail_yld.bpf.c`
Purpose: negative verifier case for nullable `yield` target misuse. Key symbol: `maybe_null_fail_yield()` unconditionally references `to->comm`/`to->pid`. Integration: paired with the positive version to check verifier annotations. Study note: demonstrates that `.yield`’s `to` pointer is also maybe-null.
