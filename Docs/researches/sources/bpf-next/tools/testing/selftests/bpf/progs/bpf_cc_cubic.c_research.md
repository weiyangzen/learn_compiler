# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_cc_cubic.c

Source group: `group-004591-3e18fb07c721`
Grouped report: `Docs/researches/groups/group-004591-3e18fb07c721_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_cc_cubic.c`
Struct_ops congestion-control sample that wraps existing kernel CUBIC helpers via `__ksym` and implements custom `cong_control`, `tcp_update_pacing_rate()`, and PRR-style `tcp_cwnd_reduction()`, exporting `cc_cubic`. Depends heavily on `bpf_tracing_net.h` TCP layout helpers; role is to validate struct_ops TCP CC via `cong_control`, with risk in reimplementing kernel-side pacing/recovery rules.
