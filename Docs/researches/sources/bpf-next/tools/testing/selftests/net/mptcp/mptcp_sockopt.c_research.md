# Research: sources/bpf-next/tools/testing/selftests/net/mptcp/mptcp_sockopt.c

Source group: `group-004648-ad178ea68de4`
Grouped report: `Docs/researches/groups/group-004648-ad178ea68de4_research.md`

## `sources/bpf-next/tools/testing/selftests/net/mptcp/mptcp_sockopt.c`
- Purpose: C selftest binary for `SOL_MPTCP` socket options, verifying `MPTCP_INFO`, `MPTCP_TCPINFO`, `MPTCP_SUBFLOW_ADDRS`, `MPTCP_FULL_INFO`, and ordinary `IP_TOS` behavior on MPTCP sockets.
- Important symbols/config: local fallback definitions for `struct mptcp_info`, `struct mptcp_subflow_data`, `struct mptcp_full_info`, and option numbers allow building against older headers; `struct so_state` stores baseline and delta observations across repeated `getsockopt()` calls.
- Key mechanics: client/server exchange data over loopback and synchronize with a pipe; `do_getsockopt_bogus_sf_data()` stress-tests ABI validation and forward-compat truncation rules; `do_getsockopt_*()` functions verify counter deltas, subflow counts, address reflection, and array sizing semantics.
- Dependencies: Linux MPTCP socket API, `struct tcp_info`, standard sockets, loopback networking, and the kernel’s implementation of the MPTCP getsockopt ABI.
- Integration role: invoked by `mptcp_sockopt.sh` inside a namespace sandbox to validate the kernel/userspace ABI independently from the larger shell scenarios.
- Risks: assert-heavy and timing-sensitive; assumes exactly one subflow and specific byte-accounting/FIN behavior, so it is tightly coupled to current ABI semantics.
- Study notes: the most ABI-relevant pieces are the size-negotiation checks in `do_getsockopt_bogus_sf_data()` and the fallback struct definitions guarded by `#ifndef`; those show how userspace is expected to tolerate kernel/header skew.
