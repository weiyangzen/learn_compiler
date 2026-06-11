# Research: sources/bpf-next/tools/perf/tests/symbols.c

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/symbols.c`
Internal symbol-table validation against a chosen DSO. It builds a `machine`/`thread` context, creates or finds a `map`, loads the DSO’s symbols, and `test_dso` checks function symbols for overlap and zero length; kernel modules are handled through existing kernel maps and subdivided DSOs are also traversed. Dependencies are DSO/map/machine/thread abstractions, the global `dso_to_test`, and symbol RB trees. Integration role is sanity checking of symbol loading and section subdivision behavior. Study note: this is structural validation only; it does not assert specific symbol names.
