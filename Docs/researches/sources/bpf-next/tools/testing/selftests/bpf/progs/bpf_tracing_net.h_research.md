# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_tracing_net.h

Source group: `group-004591-3e18fb07c721`
Grouped report: `Docs/researches/groups/group-004591-3e18fb07c721_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_tracing_net.h`
Major compatibility header for network/TCP BPF tests: defines socket/TCP constants, field aliases for kernel structs, helper wrappers like `inet_csk()`, `tcp_sk()`, `tcp_in_slow_start()`, and arch-independent macros like `tcp_jiffies32`. It is foundational glue for many networking selftests; study it first when tracing field accesses.
