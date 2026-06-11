# Research: sources/binutils-gdb/libsframe/testsuite/libsframe.find/findfunc-1.c

Source group: `group-000529-669534d9b467`
Grouped report: `Docs/researches/groups/group-000529-669534d9b467_research.md`

## `sources/binutils-gdb/libsframe/testsuite/libsframe.find/findfunc-1.c`
- Stress test for FDE lookup indirectly through `sframe_find_fre`, with three functions and both negative/positive search cases.
- Important checks: PCs before first function, between functions, and after last function must fail; PCs inside each FDE must return expected CFA values.
- Dependencies: encoder/decoder/search APIs and the common harness.
- Integration role: exercises binary-search assumptions and sorted-FDE behavior more thoroughly than the simpler `findfre` test.
- Risks/study notes: comments correctly note this is really testing the internal function-descriptor lookup path used by `sframe_find_fre`.
