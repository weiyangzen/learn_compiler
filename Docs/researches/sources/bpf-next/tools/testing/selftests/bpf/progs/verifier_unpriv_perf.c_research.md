# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_unpriv_perf.c

Source group: `group-004602-c6323a0418c9`
Grouped report: `Docs/researches/groups/group-004602-c6323a0418c9_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_unpriv_perf.c`
- Purpose: perf-event-context variant of “same spill slot used for different pointer types” rejection.
- Key symbols: `fill_of_different_pointers_ldx` stores either adjusted frame pointer or context pointer into one stack slot, then dereferences through it.
- Dependencies/integration: uses `vmlinux.h` perf-event context offsets and `bpf_misc.h` failure assertion.
- Risks/study notes: compact repro for pointer-id/path merging rules on `ldx`; useful alongside the larger unprivileged suite.
