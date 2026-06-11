# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/cpumask_failure.c

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/cpumask_failure.c`
Purpose: negative verifier suite for cpumask kfuncs and kptr handling. It defines nested invalid kptr layouts and many `__failure` programs testing unreleased refs, double release, wrong trusted-pointer types, missing RCU/null checks, invalid nested-array offsets, and bad `bpf_cpumask_populate()` arguments; integration depends on `cpumask_common.h` helpers and verifier message matching, making the main risk deliberate fragility to exact verifier diagnostics.
