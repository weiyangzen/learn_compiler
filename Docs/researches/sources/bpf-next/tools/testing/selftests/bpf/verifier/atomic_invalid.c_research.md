# Research: sources/bpf-next/tools/testing/selftests/bpf/verifier/atomic_invalid.c

Source group: `group-004605-04f10a85e816`
Grouped report: `Docs/researches/groups/group-004605-04f10a85e816_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/verifier/atomic_invalid.c`
- Purpose: compact negative-test generator for atomic ops through non-pointer registers.
- Important symbols/config: macro `__INVALID_ATOMIC_ACCESS_TEST(op)` instantiates rejection cases for `ADD`, `AND`, `OR`, `XOR`, `XCHG`, and `CMPXCHG`, all expecting `"R1 invalid mem access 'scalar'"`.
- Dependencies/integration: harness fragment only.
- Risks/study notes: duplicates `BPF_ADD` cases in the macro expansion, likely intentionally harmless redundancy.
