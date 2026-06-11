# Research: sources/bpf-next/include/uapi/linux/mptcp.h

Source group: `group-003875-fb570dcf50c2`
Grouped report: `Docs/researches/groups/group-003875-fb570dcf50c2_research.md`

## `sources/bpf-next/include/uapi/linux/mptcp.h`
- Purpose: Main MPTCP userspace ABI for socket options, per-connection info, per-subflow info, and address flags.
- Important symbols/deps: Includes both libc socket types when not in-kernel and generated `mptcp_pm.h`; key structs are `mptcp_info`, `mptcp_subflow_data`, `mptcp_subflow_addrs`, `mptcp_subflow_info`, and `mptcp_full_info`; socket opts are `MPTCP_INFO`, `MPTCP_TCPINFO`, `MPTCP_SUBFLOW_ADDRS`, `MPTCP_FULL_INFO`.
- Integration/risk/study notes: Several structs are size-negotiated/partially filled by kernel, so callers must zero and set size fields correctly; there are preserved holes and backward-compat alias macros, signaling ABI evolution constraints; study the size handshake pattern carefully.
