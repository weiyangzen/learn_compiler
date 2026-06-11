# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/tcp_ca_write_sk_pacing.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/tcp_ca_write_sk_pacing.c`
TCP congestion-control struct_ops that directly writes pacing-related fields in `struct sock`/`tcp_sock`. `write_sk_pacing_init()` sets `sk_pacing_status`, `write_sk_pacing_cong_control()` computes `sk_pacing_rate` and `app_limited`, and standard `ssthresh`/`undo_cwnd` callbacks round it out; the risk area is correctness of direct socket-field writes.
