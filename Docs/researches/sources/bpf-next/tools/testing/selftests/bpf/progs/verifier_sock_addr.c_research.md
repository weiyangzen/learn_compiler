# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_sock_addr.c

Source group: `group-004601-16061e99738c`
Grouped report: `Docs/researches/groups/group-004601-16061e99738c_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_sock_addr.c`
Purpose: validates allowed return-code ranges for `bpf_sock_addr` cgroup hooks across recvmsg/sendmsg/getpeername/getsockname/bind/connect variants. Important symbols: trivial C programs returning constants and matching `__success`/`__failure` annotations. Dependencies/integration: depends on program-type-specific verifier enforcement of return-value domains, not on helper logic. Risks/study notes: simple but ABI-relevant; the file encodes per-hook accepted ranges, e.g. recv/get* require `1`, send/connect allow `[0,1]`, bind allows `[0,3]`.
