# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/mptcp_subflow.c

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/mptcp_subflow.c`
Purpose: `sockops` plus `cgroup/getsockopt` coverage for MPTCP subflow metadata. Key symbols are global `cc`/`pid`, hash map `mptcp_sf` keyed by `mptcp_sock->token`, `mptcp_subflow()` marking subflows by creation order, and verification helpers checking `sk_mark` and congestion control on the second subflow. Dependencies/integration: `bpf_tracing_net.h`, `mptcp_bpf.h`, MPTCP CO-RE types and `bpf_setsockopt`; risk is token-scoped state is never deleted here, so the test depends on controlled lifetime and small scale.
