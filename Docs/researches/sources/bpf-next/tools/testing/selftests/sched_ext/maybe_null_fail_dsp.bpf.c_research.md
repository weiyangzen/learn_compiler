# Research: sources/bpf-next/tools/testing/selftests/sched_ext/maybe_null_fail_dsp.bpf.c

Source group: `group-004666-2d76afdbae23`
Grouped report: `Docs/researches/groups/group-004666-2d76afdbae23_research.md`

## `sources/bpf-next/tools/testing/selftests/sched_ext/maybe_null_fail_dsp.bpf.c`
Purpose: negative verifier case for nullable `dispatch` argument misuse. Key symbol: `maybe_null_fail_dispatch()` dereferences `p->scx.dsq_vtime` without a null check. Integration: userspace expects `open_and_load()` to fail. Study note: minimal repro of verifier rejecting a maybe-null pointer dereference.
