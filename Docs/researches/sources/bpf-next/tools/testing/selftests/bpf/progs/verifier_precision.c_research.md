# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_precision.c

Source group: `group-004600-03f7ba09ea27`
Grouped report: `Docs/researches/groups/group-004600-03f7ba09ea27_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_precision.c`
Precision-backtracking regression suite covering negation, endian conversions, load-acquire/store-release, loop checkpoints, conditional ops with `r10`, LSM return-range tracking, and many atomic fetch/cmpxchg precision paths. Important symbols are `precision_map`, extensive `__msg` expectations for `mark_precise`, and raw atomic/load-acquire instruction encodings that force stack or map values into precise-offset arithmetic. Integration role is deep verifier backtracking coverage; study notes are that the log assertions are as important as load success because they pin exactly where precision must propagate.
