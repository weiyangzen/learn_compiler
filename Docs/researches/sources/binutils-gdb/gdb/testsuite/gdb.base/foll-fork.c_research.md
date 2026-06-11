# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/foll-fork.c

Source group: `group-000372-3db21322c0dd`
Grouped report: `Docs/researches/groups/group-000372-3db21322c0dd_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/foll-fork.c`
Purpose: basic fork-follow test with distinct child/parent value changes and common callee. Key symbols/config: `callee(int)`, local `v`, child `v++`, parent `v--`, exit marker. Dependencies/integration: `fork`, `getpid`, `exit`. Risks/study notes: output is suppressed to keep CLI matching stable; debugger tracks process split and differing local state.
