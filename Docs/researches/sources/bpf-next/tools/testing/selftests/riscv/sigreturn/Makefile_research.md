# Research: sources/bpf-next/tools/testing/selftests/riscv/sigreturn/Makefile

Source group: `group-004664-696fda081530`
Grouped report: `Docs/researches/groups/group-004664-696fda081530_research.md`

## `sources/bpf-next/tools/testing/selftests/riscv/sigreturn/Makefile`
Purpose: builds the static `sigreturn` test.

Important symbols/configuration: `TEST_GEN_PROGS := sigreturn`; explicit static link rule from `sigreturn.c`.

Dependencies/integration: standard `../../lib.mk` selftest pattern.

Risks: static linking caveat as above.

Study notes: the associated test targets vector-state preservation across signal return.
