# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/recpar.c

Source group: `group-000374-69cf2b10ed00`
Grouped report: `Docs/researches/groups/group-000374-69cf2b10ed00_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/recpar.c`
Purpose: recursive-parameter and shadowed-local test, useful for stack/frame variable lookup in recursive contexts. Key symbols: `foo(int n)` with outer `int val = n`, inner block `char val = n ? 'y' : 'n'` hiding the outer variable, breakpoint comment on `if (val == 'y')`, recursive call `foo(n - 1)`, and `main()` verifying `foo(5) == 15`. Dependencies/integration: standalone. Risks/study notes: the same variable name in nested scopes is the interesting part; recursion gives multiple live instances for debugger disambiguation.
