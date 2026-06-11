# Research: sources/bpf-next/tools/perf/tests/demangle-ocaml-test.c

Source group: `group-004537-52e621a93d80`
Grouped report: `Docs/researches/groups/group-004537-52e621a93d80_research.md`

## `sources/bpf-next/tools/perf/tests/demangle-ocaml-test.c`
- Purpose: regression tests for OCaml symbol demangling, including cases that should remain unmangled.
- Important symbols/config: fixed test table includes `NULL` expected output for plain `main`.
- Dependencies/integration: same `dso__demangle_sym()` pathway as the Java test.
- Risks/study notes: checks both successful demangles and “do not demangle” behavior, which is useful when studying demangler dispatch rules.
