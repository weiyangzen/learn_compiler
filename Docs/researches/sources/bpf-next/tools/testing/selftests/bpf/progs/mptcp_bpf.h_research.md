# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/mptcp_bpf.h

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/mptcp_bpf.h`
Purpose: helper header for MPTCP selftests. It recreates list traversal helpers with `can_loop` in the condition and defines `mptcp_for_each_subflow()` plus `mptcp_subflow_tcp_sock()`. Study note: the additions are there to make open-coded kernel-list traversal verifier-friendly.
