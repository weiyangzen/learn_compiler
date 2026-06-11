# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_skmsg_load_helpers.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_skmsg_load_helpers.c`
SK_MSG/SK_SKB helper smoke tests with socket storage. `prog_msg_verdict_common()` creates/deletes storage on `msg->sk`, compares current PID to `task->tgid`, and returns a verdict; several entry programs reuse it. It integrates as cross-program-type availability coverage for task helpers and socket storage on SK_MSG paths.
