# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/mptcp.c

Source group: `group-004583-bba6b4df3746`
Grouped report: `Docs/researches/groups/group-004583-bba6b4df3746_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/mptcp.c`
- Purpose: multi-part MPTCP suite covering sockops socket storage, “mptcpify” socket conversion, subflow hooks, and sockmap behavior with fallback/non-fallback connections.
- Important symbols/config: `verify_tsk()` vs `verify_msk()` inspect `mptcp_storage`; `test_base()` contrasts plain TCP and MPTCP servers; `test_mptcpify()` verifies a normal TCP connect becomes MPTCP and checks `MPTCP_INFO`; `test_subflow()` sets up endpoints and checks subflow-related mark/congestion-control behavior; `test_mptcp_sockmap()` validates fallback redirect and rejection of actual MPTCP sockets in sockmap updates.
- Dependencies/integration: heavy use of network namespaces, cgroups, MPTCP socket constants, multiple skeletons (`mptcp_sock`, `mptcpify`, `mptcp_subflow`, `mptcp_sockmap`), and real socket traffic.
- Risks/study notes: broad integration suite with namespace and kernel-feature dependencies; good file to study MPTCP-related BPF hook surfaces and where MPTCP sockets are intentionally unsupported.
