# Research: sources/bpf-next/tools/testing/selftests/riscv/cfi/shadowstack.h

Source group: `group-004664-696fda081530`
Grouped report: `Docs/researches/groups/group-004664-696fda081530_research.md`

## `sources/bpf-next/tools/testing/selftests/riscv/cfi/shadowstack.h`
Purpose: declares the shadow-stack test function type, registry struct, and exported entrypoints.

Important symbols/configuration: `shstk_test_func`, `struct shadow_stack_tests`, and prototypes for the five visible tests plus `execute_shadow_stack_tests()`.

Dependencies/integration: included by the CFI source files.

Risks: `char *name` is mutable though all visible names are string literals.

Study notes: this is a thin interface header; the interesting logic is all in `shadowstack.c`.
