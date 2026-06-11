# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/tcp_ca_incompl_cong_ops.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/tcp_ca_incompl_cong_ops.c`
Negative-ish struct_ops test for TCP congestion control completeness. It defines only `ssthresh` and `undo_cwnd` in `incompl_cong_ops`, intentionally omitting required `cong_avoid()`/`cong_control()` callbacks; study it as a loader/kernel validation case rather than a full CA implementation.
