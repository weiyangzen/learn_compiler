# Research: sources/bpftrace/tests/testprogs/inline_function.c

Source group: `group-004701-116c874f99d4`
Grouped report: `Docs/researches/groups/group-004701-116c874f99d4_research.md`

## `sources/bpftrace/tests/testprogs/inline_function.c`
Purpose: exercises inlined and non-inlined calls to the same function. Important symbols: `square()` is `always_inline, used`; direct calls in `main()` should inline, pointer call through `square_ptr` should not. Integration role: supports probe resolution around inline functions and kept symbols.
