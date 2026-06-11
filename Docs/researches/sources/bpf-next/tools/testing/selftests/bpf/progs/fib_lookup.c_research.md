# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/fib_lookup.c

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/fib_lookup.c`
Purpose: thin wrapper around `bpf_fib_lookup()` for selftests. Important symbols are global input/output state `fib_params`, `fib_lookup_ret`, `lookup_flags`, and program `fib_lookup()`; integration is helper invocation coverage, with no packet parsing or policy beyond always returning `TC_ACT_SHOT`.
