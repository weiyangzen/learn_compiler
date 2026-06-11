# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_ns_current_pid_tgid.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_ns_current_pid_tgid.c`
Namespace PID/TGID helper test using `bpf_get_ns_current_pid_tgid()` from three contexts: tracepoint, cgroup/bind4, and `sk_msg`. Important globals are `dev`, `ino`, `user_pid`, and `user_tgid`; helper results are written into a `bpf_pidns_info` stack object. Integration-wise it validates cross-namespace PID lookup availability across program types.
