# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_div0.c

Source group: `group-004599-31e46c38ca6f`
Grouped report: `Docs/researches/groups/group-004599-31e46c38ca6f_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_div0.c`
- Purpose: checks runtime/verifier semantics for division and modulo by zero in 32-bit and 64-bit ALU ops.
- Important symbols/config: socket tests verify operations preserve preloaded return value `42`; tc tests verify classifer return semantics when `r0` itself is divided/modded by zero or safe divisors.
- Dependencies/integration: no helpers; pure ALU semantics tests.
- Risks/study notes: these are execution-semantics regression tests, not rejection tests: divide/mod-by-zero produces defined BPF results instead of verifier failure. Good companion to overflow tests.
