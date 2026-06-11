# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/tailcall6.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/tailcall6.c`
Verifier-oriented dynamic tail-call test where `which` must not constant-fold; `__builtin_constant_p(which)` plus `__bpf_unreachable()` enforce that. `classifier_0()` and `entry()` both tail-call using `which`, so this file studies compiler optimization interactions with verifier expectations.
