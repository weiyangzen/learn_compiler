# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/token_lsm.c

Source group: `group-004598-3db81ea40a04`
Grouped report: `Docs/researches/groups/group-004598-3db81ea40a04_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/token_lsm.c`
Purpose: LSM hooks controlling BPF token capability and command authorization for the current test PID. Important symbols: globals `my_pid`, `reject_capable`, `reject_cmd`; LSM programs `token_capable` and `token_cmd`. Dependencies/integration: relies on `lsm/bpf_token_capable` and `lsm/bpf_token_cmd` attach points plus `bpf_get_current_pid_tgid()`. Risks/study: return `-1` is the denial mechanism; gating is explicitly PID-local to avoid global side effects during tests.
