# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/set_global_vars.c

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/set_global_vars.c`
Purpose: exercise loader-side global variable relocation and access over many scalar, enum, array, nested-struct, union, and multi-dimensional forms. `test_set_globals()` reads from every declared global into volatile `a`, including nested anonymous structs/unions and enum-indexed arrays. Study note: there is almost no runtime logic; the important surface is symbol/type diversity.
