# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_sdiv.c

Source group: `group-004601-16061e99738c`
Grouped report: `Docs/researches/groups/group-004601-16061e99738c_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_sdiv.c`
Purpose: arithmetic/JIT correctness suite for signed divide and modulo in 32-bit and 64-bit forms, including zero divisors and `MIN / -1` overflow cases. Important symbols: large architecture/Clang feature gate, many small socket programs with fixed return values, and x86_64-only `__xlated` expectations showing rewritten instruction sequences around overflow-safe lowering. Dependencies/integration: depends on ISA support, JIT lowering, and compiler support for cpuv4 signed div/mod ops; otherwise falls back to `dummy_test`. Risks/study notes: this file is about generated code shape as much as result values; the overflow cases explicitly validate special-case lowering rather than generic ALU emission.
