# Research: sources/bpf-next/tools/testing/selftests/bpf/xdp_lb_bench_common.h

Source group: `group-004606-337fe5ce5f47`
Grouped report: `Docs/researches/groups/group-004606-337fe5ce5f47_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/xdp_lb_bench_common.h`
Purpose: shared constants, flags, inline helpers, and key/value structs for an XDP load-balancer benchmark. Important symbols are hashing/ring sizing constants, stats indices, encapsulation helpers `create_encap_ipv4_src`/`create_encap_ipv6_src`, and data structs like `flow_key`, `vip_definition`, `real_definition`, and `lb_stats`. Integration role: common ABI/header shared between BPF and user-space benchmark components, guarded with `__BPF__` for inline helper differences. Risks/study notes: constants encode benchmark assumptions and packet-encapsulation scheme directly; any layout change affects map/key ABI.
