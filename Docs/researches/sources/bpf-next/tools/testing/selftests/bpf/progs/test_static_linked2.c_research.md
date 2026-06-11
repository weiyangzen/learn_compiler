# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_static_linked2.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_static_linked2.c`
- Purpose/integration: companion object to `test_static_linked1.c`, with different alignments, globals, and subprog math to validate static linking/symbol coalescing behavior.
- Key symbols/deps/risks: `static_var1/2`, `rovar2`, `var2`, `subprog()`, and `handler2`; license/version symbol names intentionally differ to show name differences do not matter.
