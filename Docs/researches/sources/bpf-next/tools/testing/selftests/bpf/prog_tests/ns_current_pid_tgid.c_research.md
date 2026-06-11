# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/ns_current_pid_tgid.c

Source group: `group-004583-bba6b4df3746`
Grouped report: `Docs/researches/groups/group-004583-bba6b4df3746_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/ns_current_pid_tgid.c`
- Purpose: verifies `bpf_get_ns_current_pid_tgid`-style behavior across root and new PID namespaces for tracepoint, cgroup bind, and sk_msg contexts.
- Important symbols/config: `get_pid_tgid()` records current tid/tgid and the pid-namespace device/inode into `.bss`; `test_ns_current_pid_tgid_new_ns()` uses `clone(CLONE_NEWPID)` so the child becomes PID 1 in a new namespace; per-context helpers autoload only one program and assert `.bss->user_pid/user_tgid`.
- Dependencies/integration: uses `test_ns_current_pid_tgid.skel.h`, clone/wait, cgroup helpers, network helpers, and map/socket setup for sk_msg.
- Risks/study notes: namespace-sensitive and context-specific; the file is a clean reference for passing namespace identity into BPF through `.bss` before attaching.
