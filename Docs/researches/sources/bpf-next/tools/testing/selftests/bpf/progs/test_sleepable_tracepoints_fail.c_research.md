# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_sleepable_tracepoints_fail.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_sleepable_tracepoints_fail.c`
Single negative case: a sleepable `tp_btf.s/sched_switch` program annotated to fail with “Sleepable program cannot attach to non-faultable tracepoint”. It exists to pin attachment policy for sleepable tracing. There is no runtime logic beyond the expected verifier/attach rejection.
