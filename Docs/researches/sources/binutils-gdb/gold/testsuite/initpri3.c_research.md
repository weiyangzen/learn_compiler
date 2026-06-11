# Research: sources/binutils-gdb/gold/testsuite/initpri3.c

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/initpri3.c`
Purpose: verifies `.ctors`/`.dtors` ordering when gold translates them into `.init_array`/`.fini_array`. Important symbols are `ctors[]`, `dtors[]`, state variable `i`, and assertions in `ctor1/ctor2/dtor1/dtor2`; integration is runtime enforcement of reverse-order ctor and forward-order dtor semantics. Study note: explicit `aligned(4)` avoids ABI-inserted holes that would perturb section layout.
