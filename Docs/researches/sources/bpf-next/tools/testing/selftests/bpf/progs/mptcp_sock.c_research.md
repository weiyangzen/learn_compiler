# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/mptcp_sock.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/mptcp_sock.c`
Purpose: sockops test for distinguishing TCP vs MPTCP sockets and storing state in `sk_storage`. On `BPF_SOCK_OPS_TCP_CONNECT_CB`, it uses CO-RE to detect `is_mptcp`, optionally converts to `mptcp_sock`, and stores token/CA-name/first-subflow info; a separate fentry on `mptcp_pm_new_connection` records the token for client-side connects. Risks: behavior depends on MPTCP-specific BTF layout and that specific sockops callback.
