# Research: sources/bpf-next/net/mptcp/bpf.c

Source group: `group-004100-357bc068870d`
Grouped report: `Docs/researches/groups/group-004100-357bc068870d_research.md`

## `sources/bpf-next/net/mptcp/bpf.c`
- Purpose: minimal BPF integration for MPTCP, exposing a helper to retrieve the owning MPTCP socket from a subflow and registering a BTF fmod_ret kfunc set.
- Important symbols/config: `bpf_mptcp_sock_from_subflow()` checks full socket/TCP/MPTCP state before returning `mptcp_sk(mptcp_subflow_ctx(sk)->conn)`; `bpf_mptcp_fmodret_ids` currently contains `update_socket_protocol`.
- Dependencies: `protocol.h`, BTF kfunc infrastructure, and MPTCP subflow context accessors.
- Integration role: enables BPF-side introspection/modification points tied to MPTCP protocol hooks.
- Risks/study notes: extremely small surface area here; correctness depends on `sk_is_mptcp(sk)` meaning a subflow socket with valid `mptcp_subflow_ctx()`.
