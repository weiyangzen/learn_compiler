# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/strncmp_test.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/strncmp_test.c`
Functional and negative-verifier test for `bpf_strncmp()`. `do_strncmp` is the valid case gated by `target_pid`, while the other three probes intentionally violate helper requirements (non-const size, writable target, non-null-terminated target); study this file to understand helper-side constantness and read-only-string constraints.
