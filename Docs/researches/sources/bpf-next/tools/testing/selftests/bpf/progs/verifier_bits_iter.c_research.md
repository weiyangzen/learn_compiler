# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_bits_iter.c

Source group: `group-004598-3db81ea40a04`
Grouped report: `Docs/researches/groups/group-004598-3db81ea40a04_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_bits_iter.c`
Purpose: verifier/runtime suite for `bpf_iter_bits` kfunc iterator semantics. Important symbols: weak kfunc declarations `bpf_iter_bits_new/next/destroy`, `bits_array[511]`, failure programs for missing destroy/uninitialized iterator, and many success cases using `bpf_for_each(bits, ...)`. Dependencies/integration: uses iterator helpers from `task_kfunc_common.h`. Risks/study: important limits are `511` words max, NULL/bad-address handling, and the requirement to destroy initialized iterators.
