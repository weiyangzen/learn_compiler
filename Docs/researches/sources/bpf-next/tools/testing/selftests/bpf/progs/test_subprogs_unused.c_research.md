# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_subprogs_unused.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_subprogs_unused.c`
- Purpose/integration: loader/linker test ensuring unused `__noinline` subprograms do not break object generation.
- Key symbols/deps/risks: `unused1`, `unused2`, and trivial `main_prog`; behavior is intentionally empty.
