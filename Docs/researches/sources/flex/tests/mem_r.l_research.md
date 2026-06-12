# Research: sources/flex/tests/mem_r.l

## Purpose
This file is the reentrant variant of the memory-allocation instrumentation test. It ensures that custom allocator hooks using the prefixed reentrant signatures are called correctly and that scanner-owned memory is fully released.

## Important APIs / Data Structures
Important interfaces are `%option reentrant`, `%option prefix="test"`, `%option noyyalloc noyyrealloc noyyfree`, the `parens` start condition, and hook functions `testalloc`, `testrealloc`, and `testfree`. It reuses the pointer-tracking structures and counters from the other memory tests.

## Control Flow
The scanner rules match the other memory variants: parentheses drive start-condition stack operations and `len=` sections force larger token reads. Custom allocator hooks wrap the underlying C allocation functions, maintain the pointer table, and print traces. `main` creates a `yyscan_t`, binds stdio, runs the scanner, destroys it, frees the bookkeeping array, and then reports a leak if any scanner allocation remains.

## Dependencies
It depends on `config.h`, reentrant flex runtime types, and standard C memory/stdio facilities.

## Integration Points
This file pairs with `mem.txt` and provides the reentrant comparison point against `mem_nr.l` and `mem_c99.l`. It validates that reentrant generated code forwards the `scanner` pointer into allocator hooks.

## Risks
As in sibling tests, the tracker only covers allocations that route through the overridden flex hooks. The verbose trace output can obscure the first failing event in large logs.

## Test / Build Signals
Passing behavior is a complete allocate/reallocate/free cycle ending with zero live allocations and the final OK message. Any unknown-pointer diagnostic or nonzero outstanding memory fails the test.
