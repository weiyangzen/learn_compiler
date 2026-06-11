# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/tcp_ca_kfunc.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/tcp_ca_kfunc.c`
Struct_ops TCP congestion-control implementation that delegates behavior to existing kernel congestion-control kfuncs (`bbr_*`, `dctcp_*`, `cubictcp_*`). Each struct_ops callback is a thin wrapper, and `tcp_ca_kfunc` wires them into `tcp_congestion_ops`; the main integration interest is kfunc-based reuse of kernel algorithms inside BPF struct_ops.
