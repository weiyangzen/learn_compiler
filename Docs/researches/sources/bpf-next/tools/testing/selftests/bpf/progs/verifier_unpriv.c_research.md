# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_unpriv.c

Source group: `group-004602-c6323a0418c9`
Grouped report: `Docs/researches/groups/group-004602-c6323a0418c9_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_unpriv.c`
- Purpose: large privileged vs unprivileged verifier matrix covering pointer leaks, pointer arithmetic/comparisons, helper argument restrictions, spilled pointer corruption, mixed pointer types, and Spectre mitigations.
- Key symbols: `map_hash_8b`, `map_prog1_socket`, dummy tail-call targets, `BPF_SK_LOOKUP` macro, many `__success` + `__failure_unpriv` dual-mode tests, and `__xlated_unpriv` expectations for inserted `nospec`/dead-code sanitization.
- Dependencies/integration: touches many helpers (`bpf_map_*`, `bpf_tail_call`, `bpf_sk_lookup_*`, `bpf_sk_release`, `bpf_trace_printk`, `bpf_get_hash_recalc`, etc.) and verifier unprivileged policy logic.
- Risks/study notes: mixes security policy with speculative-execution hardening, so failures can come from pointer-type rules or from unprivileged sanitization rewrites; key study file for how verifier differentiates root vs !root semantics.
