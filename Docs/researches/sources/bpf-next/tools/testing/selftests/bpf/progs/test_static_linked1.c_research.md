# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_static_linked1.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_static_linked1.c`
- Purpose/integration: one half of a static-linking test object, checking that per-object statics, rodata, symbol names, and subprograms remain isolated when linked.
- Key symbols/deps/risks: `static_var1`, `static_var2`, `rovar1`, `var1`, `subprog()`, and `handler1`; comments call out alignment and same-name subprogram reuse across files.
