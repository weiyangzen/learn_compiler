# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/tcp_ca_unsupp_cong_op.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/tcp_ca_unsupp_cong_op.c`
Tests unsupported TCP congestion-op wiring by providing only `.get_info` in `unsupp_cong_op`. The file’s main role is validating rejection/handling of unsupported struct_ops callbacks for TCP CA.
