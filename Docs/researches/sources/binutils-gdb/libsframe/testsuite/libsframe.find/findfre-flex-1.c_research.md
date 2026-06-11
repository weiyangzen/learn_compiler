# Research: sources/binutils-gdb/libsframe/testsuite/libsframe.find/findfre-flex-1.c

Source group: `group-000529-669534d9b467`
Grouped report: `Docs/researches/groups/group-000529-669534d9b467_research.md`

## `sources/binutils-gdb/libsframe/testsuite/libsframe.find/findfre-flex-1.c`
- Equivalent to `findfre-1.c` but for V3 flex FDEs, including register-based recovery forms and undefined RA encodings.
- Helpers build one larger flex function and one smaller flex function by setting `func_info2` with `SFRAME_FDE_TYPE_FLEX`.
- Validates `sframe_find_fre` plus flex-aware accessors: CFA, FP, and RA offsets from different FRE shapes.
- Integration role: covers the more complex V3 flex format on the public search/access API surface.
- Risks/study notes: FRE raw byte arrays are handwritten; this is good for format fidelity but hard to maintain without a dump reference.
