# Research: sources/bpf-next/tools/perf/tests/demangle-java-test.c

Source group: `group-004537-52e621a93d80`
Grouped report: `Docs/researches/groups/group-004537-52e621a93d80_research.md`

## `sources/bpf-next/tools/perf/tests/demangle-java-test.c`
- Purpose: regression tests for Java symbol demangling.
- Important symbols/config: fixed `(mangled, demangled)` table passed through `dso__demangle_sym()`.
- Dependencies/integration: exercises the generic demangler exposed via `symbol.h` and returns a normal perf test status.
- Risks/study notes: coverage is table-driven and limited to representative signatures; failures log both input and expected output.
