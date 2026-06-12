# Research: sources/flex/tests/mem_nr.l

## Purpose
This is the non-reentrant/prefixed variant of the memory instrumentation test. It validates the classic flex allocator override signatures and ensures the generated scanner frees all of its own dynamic storage.

## Important APIs / Data Structures
Important elements include `%option prefix="test"`, `%option noyyalloc noyyrealloc noyyfree`, the `parens` start condition, and the same bookkeeping structures `struct memsz`, `ptrs`, `nptrs`, `arrsz`, and `total_mem`. Hook functions are `yyalloc(yy_size_t)`, `yyrealloc(void*, yy_size_t)`, and `yyfree(void*)`.

## Control Flow
Rule behavior matches the C99 version: nested parentheses exercise stack push/pop, `len=` lines precede large zero-runs, and filler is ignored. The custom allocators maintain the pointer table, print traces, and abort on unexpected pointers. `main` initializes the bookkeeping table, sets `yyin`/`yyout` directly, calls `testlex()`, destroys scanner state with `testlex_destroy()`, frees the tracker array, and then asserts that no scanner allocations remain.

## Dependencies
It depends on `config.h`, classic non-reentrant flex global variables, and standard C allocation and I/O functions.

## Integration Points
This file uses the same `mem.txt` fixture as the other memory tests and provides comparison coverage for the older non-reentrant API style.

## Risks
The test still only observes allocations routed through the overridden flex hooks. If generated code allocates through another path, the bookkeeping layer will not see it.

## Test / Build Signals
The intended signal is a balanced sequence of allocation traces terminating with zero live allocations and `TEST RETURNING OK.`. Any leftover bytes or unmatched pointer operation fails the test.
