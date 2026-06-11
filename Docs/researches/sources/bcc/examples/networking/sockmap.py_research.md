# Research: sources/bcc/examples/networking/sockmap.py

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/networking/sockmap.py`
- Purpose: demonstrates `BPF_SOCKHASH`, `SOCK_OPS`, and `SK_MSG` hooks to redirect loopback IPv4 traffic between sockets within a cgroup.
- Key symbols/config: `sock_key` identifies 5-tuple-ish socket endpoints; `bpf_sockhash()` populates `sock_hash` on established connections; `bpf_redir()` builds reverse lookup key and calls `msg_redirect_hash(..., BPF_F_INGRESS)`.
- Integration/risk/study notes: depends on cgroup v2 attachment, `BPFAttachType`, and direct map FD attachment; script has a visible bug at the end using `sleep(1)` without importing `sleep`.
