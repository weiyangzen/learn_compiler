# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_global_func9.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_global_func9.c`
Broad positive coverage for passing stack structs, map values, cast-compatible structs, globals, volatile globals, enums, arrays, and pointer-to-pointer arguments into global subprograms. Important symbols are `foo`, `bar`, `baz`, `qux`, `quux`, `quuz`, plus `map`, `global_data_x`, and `global_data_y`. It integrates as a capability matrix for subprog argument typing; study each block as a separate verifier scenario.
