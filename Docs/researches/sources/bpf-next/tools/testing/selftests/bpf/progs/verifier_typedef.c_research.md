# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_typedef.c

Source group: `group-004602-c6323a0418c9`
Grouped report: `Docs/researches/groups/group-004602-c6323a0418c9_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_typedef.c`
- Purpose: ensures CO-RE/typedef resolution works for field-offset derivation used in tracing programs.
- Key symbols: `resolve_typedef` loads `skb_shared_info.frags` via `offsetof(struct skb_shared_info, frags)` emitted as `__imm_const`.
- Dependencies/integration: depends on `vmlinux.h`, fentry attachment to `bpf_fentry_test_sinfo`, and `bpf_misc.h` test annotations.
- Risks/study notes: narrow test, but it guards BTF/typedef resolution in offset computation rather than general runtime behavior.
