# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/setget_sockopt.c

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/setget_sockopt.c`
Purpose: broad sockopt get/set selftest across LSM socket creation, sockops callbacks, and cgroup getsockopt override. It defines per-level test tables (`sol_socket_tests`, `sol_tcp_tests`, `sol_ip_tests`, `sol_ipv6_tests`), helper loops using `bpf_loop()`, bind-to-device checks, TCP special cases (`TCP_CONGESTION`, `TCP_MAXSEG`, saved SYN), counters for callback occurrences, and a cgroup getsockopt program exposing `tp->bpf_sock_ops_cb_flags`. Dependencies are CO-RE casts into `struct sock`/`struct tcp_sock`, many sockopt constants, and `CONFIG_HZ`; risk is wide kernel-version sensitivity by design.
