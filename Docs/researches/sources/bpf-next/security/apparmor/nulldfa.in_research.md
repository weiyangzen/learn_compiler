# Research: sources/bpf-next/security/apparmor/nulldfa.in

Source group: `group-004193-0152c605ff24`
Grouped report: `Docs/researches/groups/group-004193-0152c605ff24_research.md`

## `sources/bpf-next/security/apparmor/nulldfa.in`
- Purpose: embedded serialized DFA blob included directly into `lsm.c` as `nulldfa_src`.
- Integration role: loaded by `aa_setup_dfa_engine()` via `aa_dfa_unpack`, attached to `nullpdb`, and reused for null/unconfined placeholder policy objects such as `aa_alloc_null`.
- Binary/tooling relevance: this is not source logic but build-time binary data in C initializer form. Its shape must stay compatible with the DFA loader in `match.c`.
- Risks: any corruption or format mismatch breaks early AppArmor initialization and placeholder policy behavior; since it is included raw, there is no schema enforcement beyond runtime unpack/verify.
- Study notes: analyze alongside `aa_setup_dfa_engine()` and `aa_alloc_null()`, not in isolation.
