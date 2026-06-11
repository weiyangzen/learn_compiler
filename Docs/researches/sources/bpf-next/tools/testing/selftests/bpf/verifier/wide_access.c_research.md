# Research: sources/bpf-next/tools/testing/selftests/bpf/verifier/wide_access.c

Source group: `group-004606-337fe5ce5f47`
Grouped report: `Docs/researches/groups/group-004606-337fe5ce5f47_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/verifier/wide_access.c`
Purpose: macro-generated verifier tests for 64-bit loads/stores into `struct bpf_sock_addr` context fields, mainly alignment-sensitive IPv6 array members. Important symbols are the `BPF_SOCK_ADDR_STORE/LOAD` macros, `offsetof(struct bpf_sock_addr, ...)`, expected attach type `BPF_CGROUP_UDP6_SENDMSG`, and alignment-sensitive `errstr` values. Integration role: compact ABI coverage for context-access width/alignment rules. Risks/study notes: these tests encode kernel context layout assumptions directly via `offsetof`, so they are tightly coupled to UAPI struct shape.
