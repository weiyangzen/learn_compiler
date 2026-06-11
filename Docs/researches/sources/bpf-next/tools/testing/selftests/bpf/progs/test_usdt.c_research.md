# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_usdt.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_usdt.c`
- Purpose/integration: broader USDT feature test covering generic/manual attach, cookie retrieval, arg count/size queries, typed `BPF_USDT` wrappers, sibling-addressing edge cases, and x86 instruction-pointer verification.
- Key symbols/deps/risks: globals for `usdt0`, `usdt3`, `usdt12`, `usdt_sib`, and x86 `usdt_executed`. Programs mix direct `bpf_usdt_arg*()` helper usage with typed wrapper arguments; runtime correctness depends on matching probe specs and architecture-specific argument encoding.
