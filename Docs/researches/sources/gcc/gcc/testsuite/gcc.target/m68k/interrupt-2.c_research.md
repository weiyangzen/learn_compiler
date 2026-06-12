# Research: sources/gcc/gcc/testsuite/gcc.target/m68k/interrupt-2.c

## Purpose
This file stress-tests the `interrupt_handler` attribute on m68k using both a tiny and a register-heavy function body. It is a compile-only regression aimed at prologue/epilogue and register-saving correctness.

## Important APIs/Data Structures
Globals `x` and volatile `y` provide observable state. Macros `REPEAT10`, `REPEAT30`, `IN`, and `OUT` expand into many local variable definitions and assignments inside `f2`, while both `f1` and `f2` are marked `__attribute__ ((interrupt_handler))`.

## Control Flow
`f1` performs one simple assignment from volatile input. `f2` expands into a large block that snapshots `y` into many locals and then writes those locals back to `y`, creating pressure on the interrupt-handler register-save logic.

## Dependencies
The file depends only on attribute support in the m68k backend and the testsuite harness for compile success. There are no explicit options or runtime checks.

## Integration Points
This test exercises backend handling of interrupt-handler functions under both light and heavy local-variable pressure. The macro-expanded body is useful for forcing the compiler to manage many temporaries in an interrupt context.

## Risks
Without explicit assembler checks, the file only proves the compiler accepts the code. Incorrect save/restore behavior that still compiles would not be detected here.

## Test/Build Signals
The pass condition is simple compile success. The file has no `dg-final` assertions and is not executed.
