# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/sockopt_qos_to_cc.c

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/sockopt_qos_to_cc.c`
Purpose: map IPv6 traffic class to TCP congestion-control change. On `SOL_IPV6/IPV6_TCLASS`, it reads current `TCP_CONGESTION`, requires `cubic`, and switches to `reno` if the class is `0x2d`. Dependencies are mixed getsockopt/setsockopt on `ctx->sk`; risk is fixed string comparisons and reliance on CC names.
