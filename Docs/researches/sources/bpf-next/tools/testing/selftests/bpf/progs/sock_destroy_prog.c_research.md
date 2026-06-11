# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/sock_destroy_prog.c

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/sock_destroy_prog.c`
Purpose: destroy selected TCP/UDP IPv6 sockets through iterator programs using `bpf_sock_destroy`. `sock_connect()` stores cookies of connected client sockets; `iter_tcp6_client/server` and `iter_udp6_client/server` match either stored cookies or `serv_port` and destroy those sockets. Dependencies include iterator contexts and `bpf_tracing_net.h`; risk is action is destructive by design and tightly tied to test setup.
